OpenSSL命令集包括如下部分
<pre>
Standard commands
asn1parse      ca             ciphers        crl            crl2pkcs7 
dgst           dh             dhparam        dsa            dsaparam 
enc            errstr         gendh          gendsa         genrsa 
nseq           passwd         pkcs12         pkcs7          pkcs8 
rand           req            rsa            rsautl         s_client 
s_server       s_time         sess_id        smime          speed 
spkac          verify         version        x509 

Message Digest commands (see the `dgst' command for more details)
md2            md4            md5            mdc2           rmd160 
sha            sha1           

Cipher commands (see the `enc' command for more details)
base64         bf             bf-cbc         bf-cfb         bf-ecb
bf-ofb         cast           cast-cbc       cast5-cbc      cast5-cfb
cast5-ecb      cast5-ofb      des            des-cbc        des-cfb
des-ecb        des-ede        des-ede-cbc    des-ede-cfb    des-ede-ofb 
des-ede3       des-ede3-cbc   des-ede3-cfb   des-ede3-ofb   des-ofb 
des3           desx           rc2            rc2-40-cbc     rc2-64-cbc 
rc2-cbc        rc2-cfb        rc2-ecb        rc2-ofb        rc4
rc4-40
</pre>

openssl命令集充分体现了unix编程的KISS精神——每个命令的功能都简单而且独立，通过脚本语言将其组合在一起就能实现强大的功能。

这里只简单介绍一些我们常用的命令，各个命令的详细帮助可以查阅对应的manpages，

例如想知x509命令的用法就可以man x509（注：Digest和Cipher系列函数的用法基本相同，对应的manpages分为是man dgst和man enc）。


==计算文件的hash值和B64编码==
$ openssl dgst -md5 /lib/libc-2.2.5.so

$ openssl dgst -sha1 /lib/libc-2.2.5.so

== 对称加解密 ==
=== 分组密码算法Block cipher(DES，AES) ===
 openssl enc -des-cbc -K 0000000000000000 -iv 0000000000000000 -in plain.dat -out des.dat  
 openssl enc -d -des-cbc -K 0000000000000000 -iv 0000000000000000 -in des.dat  

 openssl enc -aes128-cbc -K 00000000000000000000000000000000 -iv 00000000000000000000000000000000 -in plain.dat -out des.dat  
 openssl enc -d -aes128-cbc -K 00000000000000000000000000000000 -iv 00000000000000000000000000000000 -in des.dat

=== 序列密码算法Steam Cipher ===
 openssl enc -rc4 -K 0000000000000000 -in plain.dat -out rc4.dat
 openssl enc -d -rc4 -K 0000000000000000 -in rc4.dat

== RSA ==
===产生RSA密钥对===
* 私钥不带密码保护
 openssl genrsa -out mysite.key 1024

* 私钥带密码保护
 openssl genrsa -out mysite.key -des3 -passout pass:123456 1024

* 将带密码的私钥转换为不带密码的
 openssl rsa -in mysite.key -out xxxx.key

=== RSA运算（基于1.0.1版本的pkeyutl） ===
* 签名/验签
 openssl pkeyutl -sign -inkey mysite.key -in plain.dat -out rsa-sign.dat
 openssl pkeyutl -verify -pubin -inkey mysite.pem  -in plain.dat -sigfile rsa-sign.dat

* 公钥加密/私钥解密
 openssl pkeyutl -encrypt -pubin -inkey mysite.pem -in plain.dat -out rsa-enc.dat
 openssl pkeyutl -decrypt -inkey mysite.key -in rsa-enc.dat

== ECC ==
===产生ECC密钥对===
* 产生曲线参数文件，并产生密钥对
 openssl ecparam -name CN-GM-ECC -genkey -out test.key -noout

* 私钥带密码保护
 openssl ec -in test.key -out xxxx.key -des -passout pass:123456

* 将带密码的私钥转换为不带密码的
 openssl ec -in xxxx.key -out plain.key

==构造证书请求==
* 交互式输入，此时需要手工填写一些证书项，如CN，Email等
 openssl req -key mysite.key -new -out mysite.req
 或 openssl req -key mysite.key -passin pass:123456 -new -out mysite.req (私钥带密码的情况)

* 非交互式输入，此时需要先编辑一个配置文件mysite.cnf，其内容如下：
 [ req ]
 distinguished_name     = req_distinguished_name
 prompt                 = no
 [ req_distinguished_name ]
 C                      = CN
 ST                     = SH
 L                      = Shanghai
 O                      = Koal Software
 OU                     = SSL Group
 CN                     = mysite
 emailAddress            = ssl@koal.com

然后再用-config参数执行openssl req
 openssl req -key mysite.key -new -config mysite.cnf -out mysite.req
 或 openssl req -key mysite.key -passin pass:123456 -new -config mysite.cnf -out mysite.req (私钥带密码的情况)


* 如果该证书需要有多个CN或OU，则cnf文件需要写成如下格式
 [ req ]
 distinguished_name     = req_distinguished_name
 prompt                 = no
 [ req_distinguished_name ]
 C                      = CN
 ST                     = SH
 L                      = Shanghai
 O                      = Koal Software
 1.OU                     = Dept.DEV
 2.OU                     = SSL Group
 1.CN                     = koaltester
 2.CN                     = mysite
 emailAddress            = ssl@koal.com

* 如果需要添加X509v3扩展项，则cnf文件需要补充v3相关的内容
<pre>
[ req ]
distinguished_name     = req_distinguished_name
prompt                 = no
req_extensions		   = v3_req

[ req_distinguished_name ]
CN                     = www.koal.com
C                      = CN
ST                     = SH
L                      = 上海
O                      = 上海格尔软件股份有限公司
1.OU                   = 技术平台
2.OU                   = 网关(SSL)产品部
emailAddress           = zhangxy@koal.com

[ v3_req ]
# Extensions to add to a certificate request
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName          = @alt_names

[alt_names]
DNS.1   = *.koal.com
DNS.2   = www.koal.cn
</pre>

==解析证书请求==
 openssl req -in mysite.req -text

==自签发根CA证书==
根CA的证书是自己签发的，假设已经用openssl genrsa产生了根CA的密钥对testca.key，已经用openssl req产生了证书请求testca.req，则可以通过openssl x509命令进行自签发：

 openssl x509 -req -in testca.req -signkey testca.key -out testca.pem
 或 openssl x509 -req -in testca.req -signkey testca.key -out testca.pem -passin pass:abcdef (私钥带密码的情况)

==签发用户证书==
签发用户证书和自签发根CA证书是类似的，假设已经用openssl genrsa产生了根CA的密钥对mysite.key，已经用openssl req产生了证书请求mysite.req，则可以通过openssl x509命令进行签发：

 openssl x509 -req -in mysite.req -CA testca.pem -CAkey testca.key -out mysite.pem -passin pass:abcdef  -CAcreateserial

注：x509命令的 -days 参数可以指定证书的有效期。

==PEM私钥和PKCS#8格式的互相转换==
===PEM私钥转到PKCS#8===
 openssl pkcs8 -topk8 -in mysite.key -out mysite.pk8

===PKCS#8转到PEM私钥===
 openssl rsa -in mysite.pk8 -out mysite.key

==PEM和PKCS#12格式的互相转换==
===PEM转为p12===
 openssl pkcs12 -export -inkey mysite.key -in mysite.pem -nodes -out mysite.p12  (输出不带口令的p12证书)
 或 openssl pkcs12 -export -inkey mysite.key -in mysite.pem -passout pass:123456 -out mysite.p12  (输出带口令的p12证书)
 或 openssl pkcs12 -export -inkey mysite.key -in mysite.pem -passin pass:123456 -passout pass:123456 -out mysite.p12  (私钥带密码的情况)

===p12转为PEM===
* 证书
 openssl pkcs12 -in mysite.p12 -nokeys -out mysite.pem
 或 openssl pkcs12 -in mysite.p12 -nokeys -passin pass:123456 -out mysite.pem (p12文件带口令的情况)

* 私钥
 openssl pkcs12 -in mysite.p12 -nocerts -nodes -out mysite.key (输出不加密的私钥)
 或 openssl pkcs12 -in mysite.p12 -nocerts -passout pass:123123 -out mysite.key (输出加密后的私钥)
 或 openssl pkcs12 -in mysite.p12 -nocerts -passin pass:123456 -passout pass:123123 -out mysite.key (p12文件带口令的情况)

==解析证书内容==
===完整的证书内容===
$ openssl x509 -in mysite.pem -noout -text

    Certificate:
    Data:
        Version: 1 (0x0)
        Serial Number: 1 (0x1)
        Signature Algorithm: md5WithRSAEncryption
        Issuer: C=CN, ST=SH, L=Shanghai, O=Koal Software, OU=SSL Group, CN=testca/Email=ssl@koal.com
        Validity
            Not Before: Jul 13 07:11:05 2005 GMT 
            Not After : Aug 12 07:11:05 2005 GMT
        Subject: C=CN, ST=SH, L=Shanghai, O=Koal Software, OU=SSL Group, CN=mysite/Email=ssl@koal.com
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
            RSA Public Key: (1024 bit)
                Modulus (1024 bit):
                    00:ce:71:a4:69:6d:14:a1:8c:8c:a3:50:4e:e7:10:
                    51:f1:14:f2:a0:e1:39:1e:e6:28:d2:9c:33:ac:96:
                    09:e6:4a:44:6f:3f:65:97:f8:ef:57:cd:8c:2b:c2:
                    42:ce:3a:82:b9:7b:97:f4:f7:7b:dc:ea:4a:99:34:
                    4d:0a:db:fd:61:93:05:1c:fa:b1:28:b3:b3:f0:47:
                    47:25:ce:ff:ce:b3:c0:ed:ae:6e:68:03:f1:b8:cb:
                    26:e2:00:73:65:83:5a:05:b9:ba:5e:22:5e:ab:3f:
                    a2:c4:16:0f:1b:b0:c6:c7:55:1a:92:42:d3:bb:25:
                    06:a3:03:5b:99:0d:ba:7d:93
                Exponent: 65537 (0x10001)
    Signature Algorithm: md5WithRSAEncryption
        81:ba:6f:e9:b2:6e:7d:7f:60:52:55:e0:d3:54:2d:23:52:a3:
        c7:4b:c5:53:ab:e7:af:b2:c5:c9:a4:37:15:2e:c3:1e:dc:0b:
        6b:a4:58:f0:7a:23:d2:42:81:8c:a8:27:98:94:0c:25:94:c3:
        79:49:f8:c7:84:85:a1:96:bf:ab:e3:8b:3a:61:e0:8b:c6:9f:
        99:1c:78:fc:ac:43:7c:4b:71:de:91:9c:5d:c1:2a:b7:9b:00:
        19:ce:02:d6:9c:a1:fb:fc:56:91:56:6f:3e:82:27:7b:c5:3b:
        1f:98:b4:64:96:0e:a1:19:70:fc:b3:b1:75:ff:e1:9b:b4:fe:
        b9:66

===证书中公钥对应的RSA模===
$ openssl x509 -in mysite.pem -noout -modulus
    Modulus=CE71A4696D14A18C8CA3504EE71051F114F2A0E1391EE628D29C33AC9609E64A446F3F6597F8EF57CD8C2BC242CE3A82B97B97F4F77BDCEA4A99344D0ADBFD6193051CFAB128B3B3F0474725CEFFCEB3C0EDAE6E6803F1B8CB26E2007365835A05B9BA5E225EAB3FA2C4160F1BB0C6C7551A9242D3BB2506A3035B990DBA7D93

===证书subject项（包?N，C，L等）===
$ openssl x509 -in mysite.pem -noout -subject -nameopt multiline
    subject= 
        countryName = CN
        stateOrProvinceName = SH
        localityName = Shanghai
        organizationName = Koal Software
        organizationalUnitName = SSL Group
        commonName = mysite
    emailAddress = ssl@koal.com

===证书issuer项（包?N，C，L等）===
$ openssl x509 -in mysite.pem -noout -issuer -nameopt multiline
    issuer= 
        countryName = CN
        stateOrProvinceName = SH
        localityName = Shanghai
        organizationName = Koal Software
        organizationalUnitName = SSL Group
        commonName = testca
        emailAddress = ssl@koal.com

==检查私钥和证书的匹配性==
===从证书中获取公钥的RSA模===
$ openssl x509 -in mysite.pem -noout -modulus
    Modulus=CE71A4696D14A18C8CA3504EE71051F114F2A0E1391EE628D29C33AC9609E64A446F3F6597F8EF57CD8C2BC242CE3A82B97B97F4F77BDCEA4A99344D0ADBFD6193051CFAB128B3B3F0474725CEFFCEB3C0EDAE6E6803F1B8CB26E2007365835A05B9BA5E225EAB3FA2C4160F1BB0C6C7551A9242D3BB2506A3035B990DBA7D93

===从私钥中获取RSA模===
 openssl rsa -in mysite.key -passin pass:123456 -noout -modulus
 或 openssl rsa -in mysite.key -passin pass:123456 -noout -modulus (私钥带密码的情况)
   Modulus=CE71A4696D14A18C8CA3504EE71051F114F2A0E1391EE628D29C33AC9609E64A446F3F6597F8EF57CD8C2BC242CE3A82B97B97F4F77BDCEA4A99344D0ADBFD6193051CFAB128B3B3F0474725CEFFCEB3C0EDAE6E6803F1B8CB26E2007365835A05B9BA5E225EAB3FA2C4160F1BB0C6C7551A9242D3BB2506A3035B990DBA7D93

==验证证书链==
===证书链完整的情况===
 openssl verify -CAfile testca.pem mysite.pem
 mysite.pem: OK

===证书链不完整的情况===
 openssl verify -CAfile DemoCA.pem 192.168.3.145.pem 192.168.3.145.pem
 /C=\x00C\x00N/CN=\x00D\x00e\x00m\x00o\x00C\x00A/O=\x00k\x00o\x00a\x00l/ST=\x00k\x00o\x00a\x00l
 error 2 at 1 depth lookup:unable to get issuer certificate

=== 多级CA或多个证书链的情况 ===
 mkdir ca
 cp ca-*.pem ca/    将所有CA证书复制到一个单独的目录
 c_rehash ca            创建所有CA证书的索引（基于DN项的lhash，此命令也是openssl自带的）
 openssl verify -CApath ca mysite.pem

==检查证书用途==
$ openssl x509 -purpose -noout -in 192.168.200.7.cer
    Certificate purposes:
    SSL client : Yes
    SSL client CA : No
    SSL server : No
    SSL server CA : No
    Netscape SSL server : No
    Netscape SSL server CA : No
    S/MIME signing : No
    S/MIME signing CA : No
    S/MIME encryption : No
    S/MIME encryption CA : No
    CRL signing : No
    CRL signing CA : No
    Any Purpose : Yes
    Any Purpose CA : Yes
    OCSP helper : Yes
    OCSP helper CA : No

SSL server : No表示该证书不能用作服务端证书，也即不能用作站点证书。

==构造MIME格式的PKCS7签名==
假设签名私钥为visitor.key，签名私钥对应的证书为visitor.pem，而明文文件register.txt的内容为：
    HARDDISK_SN=12345678
    MAC=000000

$ openssl smime -sign -in register.txt -signer visitor.pem -inkey visitor.key -text -out register.sig

    MIME-Version: 1.0
    Content-Type: multipart/signed; protocol="application/x-pkcs7-signature"; micalg=sha1; boundary="----707B3E8CCDAA80B36C2C778223B7D65D"
    
    This is an S/MIME signed message
    
    ------707B3E8CCDAA80B36C2C778223B7D65D
    Content-Type: text/plain
    
    HARDDISK_SN=12345678
    MAC=000000
    
    
    ------707B3E8CCDAA80B36C2C778223B7D65D
    Content-Type: application/x-pkcs7-signature; name="smime.p7s"
    Content-Transfer-Encoding: base64
    Content-Disposition: attachment; filename="smime.p7s"
    
    MIIExwYJKoZIhvcNAQcCoIIEuDCCBLQCAQExCzAJBgUrDgMCGgUAMAsGCSqGSIb3
    DQEHAaCCApswggKXMIICAAIJAIW0/cr4OM2/MA0GCSqGSIb3DQEBBQUAMIGLMQsw
    CQYDVQQGEwJDTjELMAkGA1UECBMCU0gxETAPBgNVBAcTCFNoYW5naGFpMRYwFAYD
    VQQKEw1Lb2FsIFNvZnR3YXJlMRIwEAYDVQQLEwlTU0wgR3JvdXAxEzARBgNVBAMT
    ClNTTC1EZW1vQ0ExGzAZBgkqhkiG9w0BCQEWDHNzbEBrb2FsLmNvbTAeFw0wNTEw
    MjQxMTUwNTNaFw0zMzAzMTAxMTUwNTNaMIGTMQswCQYDVQQGEwJDTjELMAkGA1UE
    CBMCU0gxETAPBgNVBAcTCFNoYW5naGFpMRYwFAYDVQQKEw1Lb2FsIFNvZnR3YXJl
    MRIwEAYDVQQLEwlTU0wgR3JvdXAxGzAZBgNVBAMeEgBTAFMATG1Li9VUWAAwADAA
    MTEbMBkGCSqGSIb3DQEJARYMc3NsQGtvYWwuY29tMIGfMA0GCSqGSIb3DQEBAQUA
    A4GNADCBiQKBgQCs5/liEi8mnyzpzzfV1Xwg5HHU7tJjdyxYUVgNq1qu8y27tpi/
    hXidL77Vclkq78T9L53zvrUeMTFZqMRzk0G5iDLbmlHaJ1gJhSugbKn2z0DSy5xL
    I7ToIXju5osFrK/m7lqcpX1aqWoFomd9bPb3rIMKmx5rlbPREKxHj/MrxQIDAQAB
    MA0GCSqGSIb3DQEBBQUAA4GBABphXSQQ6jpSgtM13ToC6c/7CTPBOCp2pD6co5ok
    vSDprYFEWbgo6iW7WSHmugfv2m/rHAYlOgTsH65/VvCU/JUJ2oXXP2JqKCqiKrhk
    krXO05Wx9w6hnl+0TpR4IDo4Ww4lPV8ivDmWOcgGOL+tQ7cOliMZIhzUaf9l9EgW
    wrgbMYIB9DCCAfACAQEwgZkwgYsxCzAJBgNVBAYTAkNOMQswCQYDVQQIEwJTSDER
    MA8GA1UEBxMIU2hhbmdoYWkxFjAUBgNVBAoTDUtvYWwgU29mdHdhcmUxEjAQBgNV
    BAsTCVNTTCBHcm91cDETMBEGA1UEAxMKU1NMLURlbW9DQTEbMBkGCSqGSIb3DQEJ
    ARYMc3NsQGtvYWwuY29tAgkAhbT9yvg4zb8wCQYFKw4DAhoFAKCBsTAYBgkqhkiG
    9w0BCQMxCwYJKoZIhvcNAQcBMBwGCSqGSIb3DQEJBTEPFw0wNjAzMzExNjAwMDNa
    MCMGCSqGSIb3DQEJBDEWBBQc0FfA8qoFFdaDekzeb+mv01RFoDBSBgkqhkiG9w0B
    CQ8xRTBDMAoGCCqGSIb3DQMHMA4GCCqGSIb3DQMCAgIAgDANBggqhkiG9w0DAgIB
    QDAHBgUrDgMCBzANBggqhkiG9w0DAgIBKDANBgkqhkiG9w0BAQEFAASBgIui/9fb
    +dtBkPbkY7wQ8uK74ckeh0JE3mGLx+232w8c0hZyXsnRKuilZAWseMVz6NPIjWUg
    aB9iISAMBoM7aSQHpOJ74N6YhZGI5sV7QZhtUX9Uefxd6ppVLolbtnggKlWK9w6h
    6pcuORPu20mC/bMlqrMShem5XlZrfZ7Y7blJ
    
    ------707B3E8CCDAA80B36C2C778223B7D65D--

==验证MIME格式的PKCS7签名==
$ openssl smime -verify -in register.sig -CAfile SSL-DemoCA.pem -signer register.pem
    Content-Type: text/plain
    
    HARDDISK_SN=12345678
    MAC=000000
    
    Verification successful

参数-signer register.pem指明了将该签名对应的证书文件输出到register.pem中。

==构造MIME格式的数字信封==
假设接收者证书为visitor.pem，该证书对应的私钥为visitor.key，需要进行数字信封的明文文件register.txt的内容为：
    HARDDISK_SN=12345678
    MAC=000000

$ openssl smime -encrypt -in register.txt -out register.env -recip visitor.pem  visitor.pem

    MIME-Version: 1.0
    Content-Disposition: attachment; filename="smime.p7m"
    Content-Type: application/x-pkcs7-mime; smime-type=enveloped-data; name="smime.p7m"
    Content-Transfer-Encoding: base64
    
    MIIBogYJKoZIhvcNAQcDoIIBkzCCAY8CAQAxggE1MIIBMQIBADCBmTCBizELMAkG
    A1UEBhMCQ04xCzAJBgNVBAgTAlNIMREwDwYDVQQHEwhTaGFuZ2hhaTEWMBQGA1UE
    ChMNS29hbCBTb2Z0d2FyZTESMBAGA1UECxMJU1NMIEdyb3VwMRMwEQYDVQQDEwpT
    U0wtRGVtb0NBMRswGQYJKoZIhvcNAQkBFgxzc2xAa29hbC5jb20CCQCFtP3K+DjN
    vzANBgkqhkiG9w0BAQEFAASBgDW1bA7BMaB1huy60ltlmAA7izhZgA/pR9eAnJsC
    SUXuIhssD9X1vwhc79smzQ9UjxUklTnEf/LdJyOQdaQkAhf56bOeDwKEqeQU16mN
    GZFw9qWfC83gSMK+DfrThysztydPMT2dxKiXex9GmAdTJBsYwPhpUxkirn18PLt1
    UCepMFEGCSqGSIb3DQEHATAaBggqhkiG9w0DAjAOAgIAoAQInsEuNNcAM3yAKPQR
    oCQOKwmhPHkSXl4j6dojhBmj8GCjeHHbY23FbWFxwIWXAmqIoow=

注意：如果明文文件是一个二进制文件（如果jpg之类），这需要在加密时指定-binary（解密时无需再指定），如：

$ openssl smime -encrypt -binary -in register.jpg -out register.env -recip visitor.pem  visitor.pem

==解密MIME格式的数字信封==
$ openssl smime -decrypt -in register.env -out register.out -inkey visitor.key

得到明文数据register.out的内容为：
    HARDDISK_SN=12345678
    MAC=000000


==解密KMAIL加密邮件==
公司KMAIL系统的加密邮件为标准SMIME格式，将其导出后可以得到envp.eml文件，内容如
<pre>
Return-Path: <zhangxy@koal.com>
X-Original-To: zhangxy@koal.com
Delivered-To: zhangxy@koal.com
Received: from mail.koal.com (localhost.domain [127.0.0.1])
	(Authenticated sender: zhangxy@koal.com)
	by mail.koal.com (Postfix) with ESMTPA id 78EF62618001
	for <zhangxy@koal.com>; Fri,  1 Nov 2013 11:19:24 +0800 (CST)
Date: Fri, 1 Nov 2013 11:19:24 +0800 (CST)
From: =?GBK?B?1cbP/tPe?= <zhangxy@koal.com>
Sender: =?GBK?B?1cbP/tPe?= <zhangxy@koal.com>
To: =?GBK?B?1cbP/tPe?= <zhangxy@koal.com>
Message-ID: <8997596.13743.1383275964450.JavaMail.root@mail.koal.com>
Subject: Test Env
MIME-Version: 1.0
Content-Type: application/pkcs7-mime; name="smime.p7m"; smime-type=enveloped-data
Content-Transfer-Encoding: base64
mail-traced-identifier: 8f49ae94-2fe3-457f-8812-81b3f53e4624
X-Mailer: U0VDVVJJVFktS01BSUwtU1lTVEVNKLCyyKu159fT08q8/ik=
ABOUT-THE-AUTHOR: KOAL,ALL RIGHTS RESERVED.2010-2013
Disposition-Notification-To: =?GBK?B?1cbP/tPe?=<zhangxy@koal.com>
mail-encrypted-identifier: true
mail-signed-identifier: true

MIAGCSqGSIb3DQEHA6CAMIACAQAxggE2MIIBMgIBADCBmjCBiTELMAkGA1UEBhMCQ04xDzANBgNV
BAgMBuS4iua1tzESMBAGA1UEBwwJ5LiK5rW35biCMS0wKwYDVQQKDCTkuIrmtbfmoLzlsJTova/k
u7bogqHku73mnInpmZDlhazlj7gxFTATBgNVBAsMDOagvOWwlOi9r+S7tjEPMA0GA1UEAwwGS29h
bENhAgxrEiLQ43m4bMfwEuowDQYJKoZIhvcNAQEBBQAEgYBb4WsOg4+VDNH/UIonkYNKaP3WACXI
4swXc3+WPL3E+f1ihh7kYej4JhmPa1UGTKoazBUQKB2fd4rkgY+Eg0fkB4sZ1A/dd6gYjStcaoAc
...
</pre>

这是一个双层的PKCS#7包，外层是pkcs7-envelopedData，内层是pkcs7-signedData，可以用smime命令的pk7out参数将SMIME格式转换为PKCS#7内容
<pre>
~$ openssl smime -in envp.eml -pk7out
-----BEGIN PKCS7-----
MIIadgYJKoZIhvcNAQcDoIIaZzCCGmMCAQAxggE2MIIBMgIBADCBmjCBiTELMAkG
A1UEBhMCQ04xDzANBgNVBAgMBuS4iua1tzESMBAGA1UEBwwJ5LiK5rW35biCMS0w
KwYDVQQKDCTkuIrmtbfmoLzlsJTova/ku7bogqHku73mnInpmZDlhazlj7gxFTAT
BgNVBAsMDOagvOWwlOi9r+S7tjEPMA0GA1UEAwwGS29hbENhAgxrEiLQ43m4bMfw
EuowDQYJKoZIhvcNAQEBBQAEgYBb4WsOg4+VDNH/UIonkYNKaP3WACXI4swXc3+W
PL3E+f1ihh7kYej4JhmPa1UGTKoazBUQKB2fd4rkgY+Eg0fkB4sZ1A/dd6gYjStc
...
-----END PKCS7-----
</pre>

使用asn1parse可用解析这个PKCS#7包
<pre>
conezxy@CONEZXY-MBA:~/Workspace/SSL/trunk/07_SRC/server/modules/sys/openssl/openssl/ut/smime$ openssl asn1parse -in envp.pem -i -dump
    0:d=0  hl=4 l=6774 cons: SEQUENCE
    4:d=1  hl=2 l=   9 prim:  OBJECT            :pkcs7-envelopedData
   15:d=1  hl=4 l=6759 cons:  cont [ 0 ]
   19:d=2  hl=4 l=6755 cons:   SEQUENCE
   23:d=3  hl=2 l=   1 prim:    INTEGER           :00
   26:d=3  hl=4 l= 310 cons:    SET
   30:d=4  hl=4 l= 306 cons:     SEQUENCE
   34:d=5  hl=2 l=   1 prim:      INTEGER           :00
   37:d=5  hl=3 l= 154 cons:      SEQUENCE
   40:d=6  hl=3 l= 137 cons:       SEQUENCE
   43:d=7  hl=2 l=  11 cons:        SET
   45:d=8  hl=2 l=   9 cons:         SEQUENCE
   47:d=9  hl=2 l=   3 prim:          OBJECT            :countryName
   52:d=9  hl=2 l=   2 prim:          PRINTABLESTRING   :CN
   56:d=7  hl=2 l=  15 cons:        SET
   58:d=8  hl=2 l=  13 cons:         SEQUENCE
   60:d=9  hl=2 l=   3 prim:          OBJECT            :stateOrProvinceName
   65:d=9  hl=2 l=   6 prim:          UTF8STRING        :上海
   73:d=7  hl=2 l=  18 cons:        SET
   75:d=8  hl=2 l=  16 cons:         SEQUENCE
   77:d=9  hl=2 l=   3 prim:          OBJECT            :localityName
   82:d=9  hl=2 l=   9 prim:          UTF8STRING        :上海市
   93:d=7  hl=2 l=  45 cons:        SET
   95:d=8  hl=2 l=  43 cons:         SEQUENCE
   97:d=9  hl=2 l=   3 prim:          OBJECT            :organizationName
  102:d=9  hl=2 l=  36 prim:          UTF8STRING        :上海格尔软件股份有限公司
  140:d=7  hl=2 l=  21 cons:        SET
  142:d=8  hl=2 l=  19 cons:         SEQUENCE
  144:d=9  hl=2 l=   3 prim:          OBJECT            :organizationalUnitName
  149:d=9  hl=2 l=  12 prim:          UTF8STRING        :格尔软件
  163:d=7  hl=2 l=  15 cons:        SET
  165:d=8  hl=2 l=  13 cons:         SEQUENCE
  167:d=9  hl=2 l=   3 prim:          OBJECT            :commonName
  172:d=9  hl=2 l=   6 prim:          UTF8STRING        :KoalCa
  180:d=6  hl=2 l=  12 prim:       INTEGER           :6B1222D0E379B86CC7F012EA
  194:d=5  hl=2 l=  13 cons:      SEQUENCE
  196:d=6  hl=2 l=   9 prim:       OBJECT            :rsaEncryption
  207:d=6  hl=2 l=   0 prim:       NULL
  209:d=5  hl=3 l= 128 prim:      OCTET STRING
      0000 - 5b e1 6b 0e 83 8f 95 0c-d1 ff 50 8a 27 91 83 4a   [.k.......P.'..J
      0010 - 68 fd d6 00 25 c8 e2 cc-17 73 7f 96 3c bd c4 f9   h...%....s..<...
      0020 - fd 62 86 1e e4 61 e8 f8-26 19 8f 6b 55 06 4c aa   .b...a..&..kU.L.
      0030 - 1a cc 15 10 28 1d 9f 77-8a e4 81 8f 84 83 47 e4   ....(..w......G.
      0040 - 07 8b 19 d4 0f dd 77 a8-18 8d 2b 5c 6a 80 1c 5d   ......w...+\j..]
      0050 - 31 b1 d4 95 10 76 10 87-93 be 16 8c a2 f8 fb c6   1....v..........
      0060 - 47 60 36 24 c9 d0 ce 36-57 ba 21 44 14 e2 d0 43   G`6$...6W.!D...C
      0070 - a3 59 14 45 b4 56 ae 57-33 53 21 8b 28 2d 6f 38   .Y.E.V.W3S!.(-o8
  340:d=3  hl=4 l=6434 cons:    SEQUENCE
  344:d=4  hl=2 l=   9 prim:     OBJECT            :pkcs7-data
  355:d=4  hl=2 l=  25 cons:     SEQUENCE
  357:d=5  hl=2 l=   8 prim:      OBJECT            :rc2-cbc
  367:d=5  hl=2 l=  13 cons:      SEQUENCE
  369:d=6  hl=2 l=   1 prim:       INTEGER           :3A
  372:d=6  hl=2 l=   8 prim:       OCTET STRING
      0000 - 2f 27 9c 2b 6e 49 2d 43-                          /'.+nI-C
  382:d=4  hl=4 l=6392 prim:     cont [ 0 ]
</pre>

使用smime命令的decrypt参数，可以解密得到内层数据（这里的zhangxy2011_enc.key对应加密证书的私钥）
 openssl smime -decrypt -inform PEM -in envp.pem -inkey zhangxy2011_enc.key -out sig.eml
或者（直接基于SMIME格式解密）
 openssl smime -decrypt -in envp.eml -inkey zhangxy2011_enc.key -out sig.eml

上面输出的sig.eml就是内层的PKCS#7签名数据并包含在一个SMIME格式中，可以使用smime -pk7out转化为标准的PKCS#7包，再使用asn1parse可以解析出来
<pre>
~$ openssl smime -pk7out -in sig.eml out sig.pem
~$ openssl asn1parse -in sig.pem -i -dump
    0:d=0  hl=4 l=4237 cons: SEQUENCE
    4:d=1  hl=2 l=   9 prim:  OBJECT            :pkcs7-signedData
   15:d=1  hl=4 l=4222 cons:  cont [ 0 ]
   19:d=2  hl=4 l=4218 cons:   SEQUENCE
   23:d=3  hl=2 l=   1 prim:    INTEGER           :01
   26:d=3  hl=2 l=  11 cons:    SET
   28:d=4  hl=2 l=   9 cons:     SEQUENCE
   30:d=5  hl=2 l=   5 prim:      OBJECT            :sha1
   37:d=5  hl=2 l=   0 prim:      NULL
   39:d=3  hl=4 l=1441 cons:    SEQUENCE
   43:d=4  hl=2 l=   9 prim:     OBJECT            :pkcs7-data
   54:d=4  hl=4 l=1426 cons:     cont [ 0 ]
   58:d=5  hl=4 l=1422 prim:      OCTET STRING
      0000 - 54 68 72 65 61 64 2d 54-6f 70 69 63 3a 20 54 65   Thread-Topic: Te
      0010 - 73 74 20 45 6e 76 0d 0a-74 68 72 65 61 64 2d 69   st Env..thread-i
      0020 - 6e 64 65 78 3a 20 41 63-37 57 73 65 57 44 55 55   ndex: Ac7WseWDUU
      0030 - 2b 35 4f 6b 63 6f 54 67-36 77 42 2b 6d 47 31 48   +5OkcoTg6wB+mG1H
      0040 - 30 57 41 67 3d 3d 0d 0a-46 72 6f 6d 3a 20 3d 3f   0WAg==..From: =?
   ...
</pre>

使用smime命令的-verify参数，可以验证该PKCS#7签名，并得到ATTACH的明文数据
<pre>
~$ openssl smime -verify -inform PEM -in sig.pem -CApath ca
Thread-Topic: Test Env
thread-index: Ac7WseWDUU+5OkcoTg6wB+mG1H0WAg==
From: =?gb2312?B?1cbP/tPe?= <zhangxy@koal.com>
To: =?gb2312?B?1cbP/tPe?= <zhangxy@koal.com>
Cc:
Bcc:
Subject: Test Env
MIME-Version: 1.0
Content-Type: multipart/alternative;
	boundary="----=_NextPart_000_0009_01CED6F4.F3A8BFD0"
Content-Class: urn:content-classes:message
Importance: normal
Priority: normal
X-MimeOLE: Produced By Microsoft MimeOLE V6.1.7601.17609

?a??? MIME ???????????????????t???

------=_NextPart_000_0009_01CED6F4.F3A8BFD0
Content-Type: text/plain;
	charset="gb2312"
Content-Transfer-Encoding: 8bit

12345678<br />
12345678<br />
<br />
<br />
<br />
<br />
<br />
--<br />
</pre>

其中CApath指定的ca目录存放公司CA根证书及二级证书，并做c_rehash处理
<pre>
$ ls -l ca
total 32
lrwxr-xr-x  1 conezxy  staff    14  9  9 16:37 14c47e74.0 -> KoalCaRoot.pem
-rwxr-xr-x  1 conezxy  staff  1646  8 10  2012 KoalCa.pem
-rwxr-xr-x  1 conezxy  staff  1410  8 10  2012 KoalCaRoot.pem
lrwxr-xr-x  1 conezxy  staff    10  9  9 16:37 d57a052c.0 -> KoalCa.pem
</pre>

== 利用s_client命令测试HTTPS ==
=== 单行请求测试 ===
 echo -e "GET / HTTP/1.1\r\nHost: localhost\r\nConnection: Keep-Alive\r\n" | openssl s_client -ign_eof --cert xxxx.cer --key xxxx.key -connect 192.168.1.78:443

=== 复杂请求的测试 ===
* 在Chrome中使用开发者模式，复制HTTP请求头
[[文件:Chrome_HttpHeader_Copy.jpg]]

* 将请求头保存到文件xxxx.header中（注意文件的格式要选择DOS格式，也即\r\n的换行模式），然后通过cat和s_client来发送

 cat xxxx.header | openssl s_client -ign_eof --cert xxxx.cer --key xxxx.key -connect 192.168.1.78:443

=== 利用s_client命令测试HTTPS的各种超时 ===
* 发送完整的HTTP Header，并用time命令测试KeepAlive超时
 echo -e "GET / HTTP/1.1\r\nHost: localhost\r\nConnection: Keep-Alive\r\n" | time openssl s_client -ign_eof -cert xxxx.cer -key xxxx.key -connect 192.168.1.78:443

* 发送不完整的HTTP Header，并用time命令测试Header超时
 echo -e "GET / HTTP/1.1" | time openssl s_client -ign_eof -cert xxxx.cer -key xxxx.key -connect 192.168.1.78:443

* 发送不完整的HTTP Body，并用time命令测试BODY超时
 echo -e "POST / HTTP/1.1\r\nHost: localhost\r\nContent-Length: 100\r\nContent-Type: text/html\r\n\r\n11111111" | time openssl s_client -ign_eof -cert xxxx.cer -key xxxx.key -connect 192.168.1.78:443


=== 利用s_client/s_server命令测试SSL传输性能 ===

服务端:

<pre>
openssl s_server -accept 9999 -cert xxx.pem -key xxx.key -quiet >/dev/null
</pre>

客户端:

<pre>
dd if=/dev/zero bs=1M count=512 | openssl s_client -connect 127.0.0.1:9999
</pre>

----

[[Category:OpenSSL]]
[[Category:SSL-DEV]]

