Welcome to the FH86XX_Cameras wiki!
本页介绍了获取root权限、设置root密码以及之后如何干扰摄像头思维的过程。
永久链接：本页介绍了获取root权限、设置root密码以及之后如何干扰摄像头思维的过程。
我猜你是在PC或笔记本上运行Linux来做这个破解。
如果没有，那你可能没戏了，因为这个过程依赖于从你的电脑或笔记本运行shell脚本。
我也假设你已经下载了主仓库里的shell脚本，如果没有，现在就从下面的链接下载，因为你需要它们来破解摄像头。
记得给你的shell脚本副本做chmod +x，这样你才能运行它们。
https://github.com/pingumacpenguin/FH86XX_Cameras/tree/main/scripts
这个过程应该能让你完全使用一台全新的开箱即用相机。
（或者你启动时按了重置按钮20秒，设置成默认状态的电脑）。
整个过程从拆开收缩膜到拿到相机只需几分钟，而且不需要安装某个可疑厂商的相机应用，或者发送你的邮箱地址，或者购买他们昂贵的“云存储”选项。
流程如下：
把摄像头从盒子里取出来，然后插上USB接口到摄像头上。
把USB线的另一端插到合适的USB适配器或笔记本的备用USB接口上。
启动摄像机
等着第二个烦人的启动提示，来自过于吵杂的摄像头扬声器。
找到摄像头AP网络。它会根据序列号随机设置SSID。它是完全开放的，没有密码。
例如，CFETA-101444-TFXBZ
用笔记本或电脑连接这个SSID（如果你有备用无线网卡，也可以用，如果有的话，如果不行就断开主WiFi，加入摄像头的SSID）。
一旦你在摄像头WiFi上有IP地址，就可以在笔记本或电脑上运行这个。
route -n

.. or .. 

sudo route -n

Copy code to clipboard
这样路由器会显示摄像头子网的信号。
# route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         192.168.55.1     0.0.0.0         UG    600    0        0 wlp4s0
Copy code to clipboard
我用的摄像头默认路由器/网关IP是192.168.55.1
你的IP可能不同（但很可能不是）。
路由器就是摄像头，所以我们要攻击的IP就是这个IP。
从仓库里拿出 shell 脚本，然后使用 ......
use_vuln.sh
或
quickroot.sh
./quickroot.sh check 192.168.55.1
Copy code to clipboard
这会把根密码设置为root（或者你调用脚本的密码，具体请查脚本）。
用用户root的Telnet连接到摄像头，并使用上述密码。
$ telnet 192.168.55.1
Trying 192.168.55.1...
Connected to 192.168.55.1.
Escape character is '^]'.
(none) login: root
Password: 


BusyBox v1.26.2 (2023-08-17 14:38:28 CST) built-in shell (ash)
Enter 'help' for a list of built-in commands.

[/app]# 
 
Copy code to clipboard
你应该能登录并看到BusyBox的shell提示。接下来我们要搭建真正的WiFi网络。
首先在摄像头上运行ifconfig，记录下wlan0的MAC地址
[/app]# ifconfig
lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

wlan0     Link encap:Ethernet  HWaddr 68:8F:C9:F0:F2:FF  
          inet addr:192.168.55.1  Bcast:192.168.55.255  Mask:255.255.255.0
          inet6 addr: fdc0:eea2:f5b8:0:6a8f:c9ff:fef0:f2f5/64 Scope:Global
          inet6 addr: fdd7:fbbf:f96c:0:6a8f:c9ff:fef0:f2f5/64 Scope:Global
          inet6 addr: fdd5:73a0:5a83:0:6a8f:c9ff:fef0:f2f5/64 Scope:Global
          inet6 addr: fe80::6a8f:c9ff:fef0:f2f5/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:67142 errors:0 dropped:16 overruns:0 frame:0
          TX packets:126259 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:5154800 (4.9 MiB)  TX bytes:9546879 (9.1 MiB)
Copy code to clipboard
接下来用 vi 编辑器修改摄像头的 icfonfig.wlan0 文件，设置你的真实 WiFi 配置。
vi /app/userdata/ifcfg.wlan0
Copy code to clipboard
根据下面的示例粘贴你的实际WiFi凭证......显然你不需要评论。
DHCP=yes
WIFI_SSID=Wibble                         # <= Your SSID Goes Here 
WIFI_SECURITY=WPA2-PSK                   # ...or whatever is appropriate for your particular WiFi
WIFI_PSK=Wobble                          # <= Your WiFi Password goes here  
Copy code to clipboard
...重启相机
reboot
Copy code to clipboard
它应该会连接到你的主WiFi。启动后，把自己的WiFi也设回主WiFi。
在路由器的DHCP池里找到新摄像头的MAC地址和IP，除非你有更简单的方法。
把它设为路由器的DHCP池中的预留。这样摄像头就会始终显示在网络上的同一个地址。
比如，如果你的摄像头显示在192.168.7.8，那就把它设为预订，那么
在笔记本或电脑上再次运行 vuln.sh 或 quickroot.sh，但这次用新的 IP
./quickroot.sh check 192.168.7.8
Copy code to clipboard
再次用telnet连接到摄像头。
现在我们可以永久将根密码设置为root（或者你选择的任何密码）。
把它放在摄像头上，而不是在你的电脑或笔记本上运行。
（注：我们在这里呼应了摄像头上的 chpasswd 命令 user：password。如果你更改其他密码或在错误的机器上运行，要小心，否则可能会出问题。
echo root:root | chpasswd; cp /etc/shadow /app/userdata/shadow; cd /app; /app/app_shadow.sh
Copy code to clipboard
你现在可以重启摄像头，应该会看到它以新的根密码重新出现在网络上。
注意：这个密码和原密码一样不安全，容易被我们最初用来访问的漏洞攻击。
这些摄像头本质上不安全。不要用它们做任何真正安全的事，也不要让它们暴露在互联网上，因为很容易被利用。
rtsp 多播流默认开启，示例网址如下。
rtsp://admin:admin123456@[IP]:8554/profile0 # for full res (720p) and profile1 for lowres.
Copy code to clipboard
而ONVIF则不是。
要开启 ONVIF，你需要在你的电脑或笔记本上运行这个仓库里的 update_env.sh 脚本。
运行方式如下。
./update_env.sh 192.168.7.8 1300 onvif=yes
<WRITEENV_ACK>ok</WRITEENV_ACK>
./update_env.sh 192.168.7.8 1300 onvif_port=6688
<WRITEENV_ACK>ok</WRITEENV_ACK>
Copy code to clipboard
为了证明ONVIF有效，连接你的ONVIF客户端并提出几个请求。
仓库里有个简单的test_onvif.sh脚本，和其他bash脚本一起。
脚本应返回 GetProfiles/ > 请求< ovif 的结果。
它假设你已经安装了 curl 和 xmllint，所以先检查并安装这些包。
你可以按照下面的示例来运行。
test_onvif.sh 
Copy code to clipboard
...或者......
./test_onvif.sh 192.168.7.4 6688
Copy code to clipboard
典型输出如下。
<?xml version="1.0" encoding="UTF-8"?>
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope" xmlns:e="http://www.w3.org/2003/05/soap-encoding" xmlns:wsa="http://www.w3.org/2005/08/addressing" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:wsaw="http://www.w3.org/2006/05/addressing/wsdl" xmlns:wsnt="http://docs.oasis-open.org/wsn/b-2" xmlns:wstop="http://docs.oasis-open.org/wsn/t-1" xmlns:wsntw="http://docs.oasis-open.org/wsn/bw-2" xmlns:wsrf-rw="http://docs.oasis-open.org/wsrf/rw-2" xmlns:wsrf-r="http://docs.oasis-open.org/wsrf/r-2" xmlns:wsrf-bf="http://docs.oasis-open.org/wsrf/bf-2" xmlns:wsdl="http://schemas.xmlsoap.org/wsdl" xmlns:wsoap12="http://schemas.xmlsoap.org/wsdl/soap12" xmlns:http="http://schemas.xmlsoap.org/wsdl/http" xmlns:d="http://schemas.xmlsoap.org/ws/2005/04/discovery" xmlns:wsadis="http://schemas.xmlsoap.org/ws/2004/08/addressing" xmlns:tt="http://www.onvif.org/ver10/schema" xmlns:tns1="http://www.onvif.org/ver10/topics" xmlns:tds="http://www.onvif.org/ver10/device/wsdl" xmlns:trt="http://www.onvif.org/ver10/media/wsdl" xmlns:tev="http://www.onvif.org/ver10/events/wsdl" xmlns:timg="http://www.onvif.org/ver20/imaging/wsdl" xmlns:tst="http://www.onvif.org/ver10/storage/wsdl" xmlns:dn="http://www.onvif.org/ver10/network/wsdl" xmlns:tptz="http://www.onvif.org/ver20/ptz/wsdl" xmlns:tan="http://www.onvif.org/ver20/analytics/wsdl" xmlns:axt="http://www.onvif.org/ver20/analytics" xmlns:tmd="http://www.onvif.org/ver10/deviceIO/wsdl" xmlns:ter="http://www.onvif.org/ver10/error">
  <s:Body>
    <tds:GetCapabilitiesResponse>
      <tds:Capabilities>
        <tt:Analytics>
          <tt:XAddr>http://192.168.7.4:6688/onvif/analytics_service</tt:XAddr>
          <tt:RuleSupport>true</tt:RuleSupport>
          <tt:AnalyticsModuleSupport>true</tt:AnalyticsModuleSupport>
        </tt:Analytics>
        <tt:Device>
          <tt:XAddr>http://192.168.7.4:6688/onvif/device_service</tt:XAddr>
          <tt:Network>
            <tt:IPFilter>false</tt:IPFilter>
            <tt:ZeroConfiguration>false</tt:ZeroConfiguration>
            <tt:IPVersion6>false</tt:IPVersion6>
            <tt:DynDNS>false</tt:DynDNS>
            <tt:Extension>
              <tt:Dot11Configuration>false</tt:Dot11Configuration>
            </tt:Extension>
          </tt:Network>
          <tt:System>
            <tt:DiscoveryResolve>false</tt:DiscoveryResolve>
            <tt:DiscoveryBye>true</tt:DiscoveryBye>
            <tt:RemoteDiscovery>false</tt:RemoteDiscovery>
            <tt:SystemBackup>false</tt:SystemBackup>
            <tt:SystemLogging>true</tt:SystemLogging>
            <tt:FirmwareUpgrade>true</tt:FirmwareUpgrade>
            <tt:SupportedVersions>
              <tt:Major>17</tt:Major>
              <tt:Minor>12</tt:Minor>
            </tt:SupportedVersions>
            <tt:SupportedVersions>
              <tt:Major>2</tt:Major>
              <tt:Minor>6</tt:Minor>
            </tt:SupportedVersions>
            <tt:SupportedVersions>
              <tt:Major>2</tt:Major>
              <tt:Minor>4</tt:Minor>
            </tt:SupportedVersions>
            <tt:SupportedVersions>
              <tt:Major>2</tt:Major>
              <tt:Minor>0</tt:Minor>
            </tt:SupportedVersions>
            <tt:Extension>
              <tt:HttpFirmwareUpgrade>true</tt:HttpFirmwareUpgrade>
              <tt:HttpSystemBackup>false</tt:HttpSystemBackup>
              <tt:HttpSystemLogging>false</tt:HttpSystemLogging>
              <tt:HttpSupportInformation>false</tt:HttpSupportInformation>
            </tt:Extension>
          </tt:System>
          <tt:IO>
            <tt:InputConnectors>0</tt:InputConnectors>
            <tt:RelayOutputs>0</tt:RelayOutputs>
            <tt:Extension>
              <tt:Auxiliary>false</tt:Auxiliary>
              <tt:Extension/>
            </tt:Extension>
          </tt:IO>
          <tt:Security>
            <tt:TLS1.1>false</tt:TLS1.1>
            <tt:TLS1.2>false</tt:TLS1.2>
            <tt:OnboardKeyGeneration>false</tt:OnboardKeyGeneration>
            <tt:AccessPolicyConfig>false</tt:AccessPolicyConfig>
            <tt:X.509Token>false</tt:X.509Token>
            <tt:SAMLToken>false</tt:SAMLToken>
            <tt:KerberosToken>false</tt:KerberosToken>
            <tt:RELToken>false</tt:RELToken>
            <tt:Extension>
              <tt:TLS1.0>false</tt:TLS1.0>
              <tt:Extension>
                <tt:Dot1X>false</tt:Dot1X>
                <tt:SupportedEAPMethod>0</tt:SupportedEAPMethod>
                <tt:RemoteUserHandling>false</tt:RemoteUserHandling>
              </tt:Extension>
            </tt:Extension>
          </tt:Security>
        </tt:Device>
        <tt:Events>
          <tt:XAddr>http://192.168.7.4:6688/onvif/event_service</tt:XAddr>
          <tt:WSSubscriptionPolicySupport>true</tt:WSSubscriptionPolicySupport>
          <tt:WSPullPointSupport>true</tt:WSPullPointSupport>
          <tt:WSPausableSubscriptionManagerInterfaceSupport>false</tt:WSPausableSubscriptionManagerInterfaceSupport>
        </tt:Events>
        <tt:Imaging>
          <tt:XAddr>http://192.168.7.4:6688/onvif/image_service</tt:XAddr>
        </tt:Imaging>
        <tt:Media>
          <tt:XAddr>http://192.168.7.4:6688/onvif/media_service</tt:XAddr>
          <tt:StreamingCapabilities>
            <tt:RTPMulticast>false</tt:RTPMulticast>
            <tt:RTP_TCP>true</tt:RTP_TCP>
            <tt:RTP_RTSP_TCP>true</tt:RTP_RTSP_TCP>
          </tt:StreamingCapabilities>
          <tt:Extension>
            <tt:ProfileCapabilities>
              <tt:MaximumNumberOfProfiles>10</tt:MaximumNumberOfProfiles>
            </tt:ProfileCapabilities>
          </tt:Extension>
        </tt:Media>
        <tt:PTZ>
          <tt:XAddr>http://192.168.7.4:6688/onvif/ptz_service</tt:XAddr>
        </tt:PTZ>
        <tt:Extension>
          <tt:DeviceIO>
            <tt:XAddr>http://192.168.7.4:6688/onvif/deviceIO_service</tt:XAddr>
            <tt:VideoSources>1</tt:VideoSources>
            <tt:VideoOutputs>0</tt:VideoOutputs>
            <tt:AudioSources>1</tt:AudioSources>
            <tt:AudioOutputs>1</tt:AudioOutputs>
            <tt:RelayOutputs>0</tt:RelayOutputs>
          </tt:DeviceIO>
        </tt:Extension>
      </tds:Capabilities>
    </tds:GetCapabilitiesResponse>
  </s:Body>
</s:Envelope>
Copy code to clipboard
这显示了相机曝光的服务内容。
<tt:XAddr>http://192.168.7.4:6688/onvif/analytics_service</tt:XAddr>
<tt:XAddr>http://192.168.7.4:6688/onvif/deviceIO_service</tt:XAddr>
<tt:XAddr>http://192.168.7.4:6688/onvif/device_service</tt:XAddr>
<tt:XAddr>http://192.168.7.4:6688/onvif/event_service</tt:XAddr>
<tt:XAddr>http://192.168.7.4:6688/onvif/image_service</tt:XAddr>
<tt:XAddr>http://192.168.7.4:6688/onvif/media_service</tt:XAddr>
<tt:XAddr>http://192.168.7.4:6688/onvif/ptz_service</tt:XAddr>
Copy code to clipboard
这些服务的具体功能目前尚不清楚，所以我就把这留给读者自行去了解。
如果我自己在这方面取得了重大进展，我会把它们记录在维基上。
显然还有更强大的控制方式，但你想怎么操作还是看你自己。
例如，如果你用的是 ZoneMinder，它有一个叫 zmonvif-probe 的测试 perl 脚本
我们可以用这个来检查摄像头上的档案......下面是示例。
 zmonvif-probe.pl profiles http://192.168.7.8:6688/onvif/device_service 1.2 admin admin123456
Copy code to clipboard
PROFILE_000, PROFILE_000, H264, 1280, 720, 15, RTP-Unicast, rtsp://192.168.7.8:8554/profile0
PROFILE_000, PROFILE_000, H264, 1280, 720, 15, RTP-multicast, rtsp://192.168.7.8:8554/profile0
PROFILE_000, PROFILE_000, H264, 1280, 720, 15, RTP-Multicast, rtsp://192.168.7.8:8554/profile0
PROFILE_001, PROFILE_001, H264, 640, 360, 15, RTP-Unicast, rtsp://192.168.7.8:8554/profile1
PROFILE_001, PROFILE_001, H264, 640, 360, 15, RTP-multicast, rtsp://192.168.7.8:8554/profile1
PROFILE_001, PROFILE_001, H264, 640, 360, 15, RTP-Multicast, rtsp://192.168.7.8:8554/profile1
Copy code to clipboard
..就这些。摄像头完全被破坏了，我们甚至都没拆开盖子。
注意：它仍然会尝试ping一些随机的中国IP，作为keepalive，也可能做其他恶劣行为，但你可以毒害它的DNS，控制这种乱七八糟的行为。
你甚至可以让摄像头与本地服务器通信，发送警报和/或视频片段。 我把这当作一个以后练习的练习。
如果你有任何聪明的建议，欢迎私信我。
我通过将他们的主机记录指向我子网的一个假IP，从而毒害我的OpenWRT路由器上的可疑DNS请求。
￼
（摄像头的阿波罗二进制试图与这些主机对话，可能还有其他主机，Android/Apple 应用也可能与其他主机通信。）
devpush-hapseemate.dayunlinks.cn
upgrade.hapsee.cn
user.hapseemate.cn
wechat.hapseemate.cn

Copy code to clipboard
￼
页面11
查找页面或章节
家庭结构
首页
\app\prodid\PYNWN‐01\config\app.cfg 的结构
\app\prodid\PYNWN‐01\config\app.cfg\app\prodid\PYNWN‐01\config\app.c…
\app\prodid\PYNWN‐01\config\board.cfg 的结构
\app\prodid\PYNWN‐01\config\board.cfg\app\prodid\PYNWN‐01\config\boar…
阿波罗与面条的结构
阿波罗与面条
DMESG的结构
DMESG
基于FH86XX的摄像头根漏洞结构。这可能，也可能在你的相机上无法使用。使用风险完全自负。
基于FH86XX的摄像头根漏洞。这可能，也可能在你的相机上无法使用。使用风险完全自负。基于FH86XX的摄像头根漏洞。这可能…
《从零到英雄：5分钟》的结构
5分钟内从零到英雄
本页介绍了获取root权限、设置root密码以及之后如何干扰摄像头思维的过程。
平移变焦的结构
平移变焦
串行登录结构
串行登录
upx填充二进制的结构。
UPX填充的二进制。
我们接下来的方向的结构。
我们接下来该怎么走。
本地克隆这个维基
