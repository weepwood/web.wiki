> 概述：为了方便在文档中插入应用协议链接（URL Scheme），例如 `weixin://open`，本文提供了一种方法，可以将上述链接转为普通的超链接：[https://url.halo.wang/#weixin://open](https://url.halo.wang/#weixin://open)。实现了在文档中插入链接，点击链接即可快速打开本地笔记、打开本地应用程序等功能。最后还通过编写脚本程序，并自定义协议 `openfile:`，实现打开本地文件功能。

##  URL Scheme 简介
说到链接（URL），最常见的就是网址链接，例如 [https://www.baidu.com ](https://www.baidu.com )，一般情况 URL 由以下部分组成：

[![](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676906598187-07b78ecb-9f38-4789-aaaa-ea517594720d.png#averageHue=%23e2bc11&clientId=u1488df4d-e966-4&from=paste&id=EfUnf&originHeight=241&originWidth=2493&originalType=url&ratio=1.375&rotation=0&showTitle=false&status=done&style=stroke&taskId=ucdde5b19-1510-406f-bba7-c31eb528063&title=)](https://developer.mozilla.org/zh-CN/docs/Learn/Common_questions/Web_mechanics/What_is_a_URL)

但除了常用的使用 `http` 协议（Scheme、Protocol）的链接外，还有 `mailto` 打开邮件客户端、`file` 打开本地资源 、`ftp` 文件传输协议等。
此外我们还可以自定义应用协议链接（URL Scheme）用来打开不同的应用程序，通过传递指定参数，执行特定的操作。
就比如使用百度网盘网页版时，下载大文件会让我们跳转到客户端程序，通过该功能可以方便打开客户端，弥补一些网页端无法实现的功能。这里再举个例子，如果电脑安装了微信，在浏览器地址栏输入：`weixin://open` 就会打开微信客户端。

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676905637087-49e6ce8b-3093-46ca-8c97-07b7da3ba3f5.png#averageHue=%237c7c7b&clientId=uc78fb6df-07f8-4&from=paste&height=219&id=Z0Ta5&name=image.png&originHeight=301&originWidth=609&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=23158&status=done&style=stroke&taskId=u5cfd657c-1fde-44e1-8455-707be6a1c13&title=&width=442.90909090909093)

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676905975768-06605867-c114-4ace-a616-2256a954a4f9.png#averageHue=%23222222&clientId=uc78fb6df-07f8-4&from=paste&height=272&id=hEi4q&name=image.png&originHeight=374&originWidth=496&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=21449&status=done&style=stroke&taskId=uef4c20f4-5e3c-43fd-b14e-418392da1fa&title=&width=360.72727272727275)

但是，包括语雀在内的大多数在线文档工具，插入的超链接只能以 http、mailto 等常规协议开头，可能是考虑到不利于用户安全、多平台同步、在线协同等原因。毕竟点击链接，就直接调用本地程序，是有一定风险存在，安全固然重要，但对个人笔记来说，却失去了点击链接就访问的便捷。
> 强调一下，这里包括以下内容，仅适用于个人笔记，此外对于一切外来的不明链接，请谨慎点击。

##   将特殊的 Scheme 转为普通的 HTTP 链接
既然不能直接插入自定义的链接，那就将其伪装成为 http 的链接不久可以了吗，实现起来也非常简单，我的思路是将自定义链接放到 URL 的锚点（Anchor），也就 URL 的 `#` 符号的后面，然后通过 JS 跳转到对应链接。
代码实现如下：
```javascript
// 获取 URL 中的 hash 值
let scheme = window.location.hash.substring(1);
toScheme(scheme);

function toScheme(scheme) {
  let hash = document.getElementById("hash");
  if (scheme) {
    // 进行跳转
    window.location.replace(scheme);
    hash.innerHTML = `<a href=${scheme}>${decodeURIComponent(scheme)}</a>`;
  } else {
    hash.innerHTML = `NONE`;
  }
}

// 监听 URL 中 hash 变化
window.addEventListener("hashchange", function (event) {
  scheme = window.location.hash.substring(1);
  toScheme(scheme);
});
```
效果如下：如果电脑安装微信客户端，点击该链接：[https://url.halo.wang/#weixin://open](https://url.halo.wang/#weixin://open) ，若初次访问需要浏览器进行二次确定，如果点击始终允许后，之后再次访问就可以直接打开微信。

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676907076690-4c33cdf4-de05-4ed3-bc2f-602d888ec82a.png#averageHue=%233c3b3b&clientId=u1488df4d-e966-4&from=paste&height=192&id=u0c9b9627&name=image.png&originHeight=284&originWidth=710&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=16007&status=done&style=stroke&taskId=u1de9d6a9-8f97-41f4-835b-2f65ae89424&title=&width=480.54547119140625)

> 该网站部署在 [Netlify](https://www.netlify.com/) 上，你也可以 clone 源代码部署到自己的域名下，[GitHub 地址](https://github.com/weepwood/weepwood-scheme-to-url)。

##   打开本地笔记软件
当然使用该功能，并不是为了考虑怎么优雅的打开微信，如果你恰好使用 [Obsidian](https://obsidian.md/)、OneNote 等本地笔记软件，这些笔记软件，会生成指向对应笔记的链接。
例如：

- [obsidian://open?vault=Obsidian%20Vault&file=2023-02-20](obsidian://open?vault=Obsidian%20Vault&file=2023-02-20)
- [onenote:#页面测试&section-id={4CBB3981-A285-49EA-B562-3994A5929DAE}](onenote:#页面测试&section-id={4CBB3981-A285-49EA-B562-3994A5929DAE})

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676908512305-bdcea854-274c-463d-951f-24ab847e07b0.png#averageHue=%232f2f2f&clientId=u1488df4d-e966-4&from=paste&height=440&id=MDYtF&name=image.png&originHeight=605&originWidth=474&originalType=binary&ratio=1.375&rotation=0&showTitle=true&size=59765&status=done&style=stroke&taskId=u24350f46-72a9-4d93-a7e7-8a0c4138c4a&title=Obsidian&width=344.72727272727275 "Obsidian")

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676908644418-738e1eca-e4b4-4afa-b3d5-72d83aa94d34.png#averageHue=%23939190&clientId=u1488df4d-e966-4&from=paste&height=541&id=udb970726&name=image.png&originHeight=709&originWidth=725&originalType=binary&ratio=1.375&rotation=0&showTitle=true&size=86523&status=done&style=stroke&taskId=ue214f2b0-0375-4cb3-aae2-2074e4d865a&title=OneNote&width=553.5454711914062 "OneNote")

但在语雀内无法直接点击打开，但通过以上方法，将对应链接复制到 `url.halo.wang#` 后，便可以实现本地笔记在浏览器中进行方便调用：

- [url.halo.wang/#obsidian://open?vault=Obsidian%20Vault&file=2023-02-20](https://url.halo.wang/#obsidian://open?vault=Obsidian%20Vault&file=2023-02-20)
- [url.halo.wang/#onenote://#页面测试&section-id={4CBB3981-A285-49EA-B562-3994A5929DAE}](https://url.halo.wang/#onenote://#页面测试&section-id={4CBB3981-A285-49EA-B562-3994A5929DAE})

> 值得注意的是：这是在同一设备下，通过浏览器进行快速调用，若在其他设备上，笔记软件的内容如果没有进行同步，是无法实现点击上面的链接，跳转到对应的本地笔记。

##   打开本地文件夹
调用 URL Scheme 其本质是调用本地应用程序，具体能够实现什么功能，取决于调用什么应用程序，下面我就简单实现了利用 URL Scheme 链接，打开 Windows 系统下本地文件或文件夹的功能。
### 1. 功能快速实现
只需要简单三步就可以实现该功能：

1. 下载 [openfile.reg](https://www.yuque.com/attachments/yuque/0/2023/reg/10369700/1677150023790-f0edb694-e53e-45ac-ba56-a4224b1a4bd8.reg?_lake_card=%7B%22src%22%3A%22https%3A%2F%2Fwww.yuque.com%2Fattachments%2Fyuque%2F0%2F2023%2Freg%2F10369700%2F1677150023790-f0edb694-e53e-45ac-ba56-a4224b1a4bd8.reg%22%2C%22name%22%3A%22openfile.reg%22%2C%22size%22%3A572%2C%22ext%22%3A%22reg%22%2C%22source%22%3A%22%22%2C%22status%22%3A%22done%22%2C%22download%22%3Atrue%2C%22taskId%22%3A%22u9907cce4-ecc3-4693-a903-7c0901ce513%22%2C%22taskType%22%3A%22upload%22%2C%22type%22%3A%22%22%2C%22__spacing%22%3A%22both%22%2C%22mode%22%3A%22title%22%2C%22id%22%3A%22jbeiv%22%2C%22margin%22%3A%7B%22top%22%3Atrue%2C%22bottom%22%3Atrue%7D%2C%22card%22%3A%22file%22%7D)，双击确定导入注册表程序。
2. 在 D 盘下创建 App 文件夹，在 App 文件夹下创建 Script 文件夹。
3. 下载 [openfile.zip](https://www.yuque.com/attachments/yuque/0/2023/zip/10369700/1677149135875-b40e626c-12af-43c8-bebf-1f5ba752df4f.zip?_lake_card=%7B%22src%22%3A%22https%3A%2F%2Fwww.yuque.com%2Fattachments%2Fyuque%2F0%2F2023%2Fzip%2F10369700%2F1677149135875-b40e626c-12af-43c8-bebf-1f5ba752df4f.zip%22%2C%22name%22%3A%22openfile.zip%22%2C%22size%22%3A9776482%2C%22ext%22%3A%22zip%22%2C%22source%22%3A%22%22%2C%22status%22%3A%22done%22%2C%22download%22%3Atrue%2C%22taskId%22%3A%22u1525a071-8d05-4029-ac85-23ddb465ac5%22%2C%22taskType%22%3A%22upload%22%2C%22type%22%3A%22application%2Fx-zip-compressed%22%2C%22__spacing%22%3A%22both%22%2C%22mode%22%3A%22title%22%2C%22id%22%3A%22bQhm0%22%2C%22margin%22%3A%7B%22top%22%3Atrue%2C%22bottom%22%3Atrue%7D%2C%22card%22%3A%22file%22%7D)，解压得到 openfile.exe 文件，然后将 openfile.exe 文件放置到 D:\App\Script 文件夹下，如下图所示。

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1677151020324-cf047590-304b-4c1f-a3ab-c03e22e6fcf0.png#averageHue=%23eac363&clientId=u08e440e8-d325-4&from=paste&height=344&id=bTJ5Y&name=image.png&originHeight=473&originWidth=1395&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=73772&status=done&style=stroke&taskId=uc79152c9-e2fe-4cfe-8109-087784f759d&title=&width=1014.5454545454545)


> 注意：这里的 D:\App\Script 文件夹位置和 openfile.exe 文件名不能修改。

结合自定义协议转 HTTP 链接的功能，最终实现效果如下图所示。
打开 Host 文件夹：[openfile:\\C:\Windows\System32\drivers\etc](https://url.halo.wang/#openfile:\\C:\Windows\System32\drivers\etc)
![1.gif](https://cdn.nlark.com/yuque/0/2023/gif/10369700/1676912613743-9c414bc4-d153-460e-b099-466746b7af71.gif#averageHue=%23232323&clientId=u1488df4d-e966-4&from=drop&id=kfY7x&name=1.gif&originHeight=989&originWidth=1883&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=686109&status=done&style=stroke&taskId=u8a317d75-cb4f-42de-a92c-e6768facad5&title=)
> 到这里就已经全部实现了，利用链接打开本地文件的功能。
> 如果想要了解原理或想自定义的，可以酌情展开第 4 和第 5 小节的内容。

### 2. 该功能的意义
有时候使用在线笔记或者 TodoList 例如滴答清单，在进行学习工作时，避免不了打开本地存放的文件。一般的打开文件夹操作无非下面两种：

- 虽然可以通过将文件夹地址，保存到文档中，使用时候复制文件地址，再打开对应地址的文件，但是不够优雅和便捷。
- 或者使用 [uTools](https://u.tools/) 等效率工具，但是也至少需要选中文件路径，再调出打开文件面板，后再点击打开，这三步骤。

但本着越高频使用的功能，就应该越便捷越触手可及的想法，结合利用 URL Scheme 调用本地程序的方法，于是答案就简单明了。通过自定义一个 URL Scheme，将文件路径作为参数，传入到具有打开文件功能的脚本程序，就可以像打开网页链接一样，方便的打开本地文件、程序、文件夹。
最后可以将链接插入语雀目录、在线文档、清单等方便个人在本地使用。
### 3. 功能实现思路
如果你有类似的需求，以下内容或许对你有些参考，实现的大致思路如下：

- 在注册表中定义 URL Scheme，并指定需要调用的脚本程序的文件地址。
- 编写脚本程序，程序需要处理传递的文件路径，然后打开对应文件，这里只实现了最简单的打开文件功能，如果你有其他更好的想法，也可以进行讨论分享。
### 4. 自定义 URL Scheme
【选择性了解】学习如何定义 URL Scheme协议是存放在系统的注册表中，这里以微信为例，可以先了解一下是如何自定义 URL Scheme，然后再自己模仿着进行定义。
win + R 输入 regedit 打开注册表编辑器

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676910268930-c38b8072-0a91-4eae-bf2c-b6539400c5cc.png#averageHue=%23ebeae9&clientId=u1488df4d-e966-4&from=paste&height=186&id=K7ttt&name=image.png&originHeight=303&originWidth=554&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=42053&status=done&style=stroke&taskId=u8b68e3cf-22c8-4ec6-8592-502361f3505&title=&width=340.9090881347656)

搜索 `计算机\HKEY_CLASSES_ROOT\weixin` 

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676910468278-3644aa87-1c01-430e-b2db-0faf0d0d1126.png#averageHue=%23faf3f0&clientId=u1488df4d-e966-4&from=paste&height=220&id=ON89u&name=image.png&originHeight=257&originWidth=584&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=47416&status=done&style=stroke&taskId=u1cf5d3fb-c5ed-4d9f-8a37-b03a3f6a6a6&title=&width=500)

可以看到在 `HKEY_CLASSES_ROOT` 下定义了 `weixin` 项，`weixin` 项下定义了两个并列子项：`DefaultIcon`（可选）和 `shell`。

1. `weixin` 项中有字符串 `URL Protocol` 对应 `weixinProtocol` 数据，同时 `weixin` 也表示链接的协议，之后使用都需要以 `weixin:` 进行调用。

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676913263581-a3308921-f7d6-4e1b-a1ff-f7430cf50a1e.png#averageHue=%23f9f6f4&clientId=u1488df4d-e966-4&from=paste&height=194&id=Iv44Y&name=image.png&originHeight=316&originWidth=814&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=67460&status=done&style=stroke&taskId=uabe74f2a-4500-4df3-99d7-0c11548f799&title=&width=500)

2. `shell` 下的 `open` 下的 `command` 项默认数据设置为微信应用 .exe 的安装位置 加 `"%1"`，`%1` 是传入程序参数的占位符

![image.png](https://cdn.nlark.com/yuque/0/2023/png/10369700/1676910647279-412b66c7-21f4-4de4-9e83-4bebd97a265f.png#averageHue=%23faf6f3&clientId=u1488df4d-e966-4&from=paste&height=169&id=YY7lX&name=image.png&originHeight=248&originWidth=734&originalType=binary&ratio=1.375&rotation=0&showTitle=false&size=47934&status=done&style=stroke&taskId=u321a55e6-5838-4254-b9e8-bd2b5132d36&title=&width=500)

> 也就是说在 `HKEY_CLASSES_ROOT` 下定义一个项，例如：`openfile`，在 `xxxx` 下需要按照父子关系依次定义 `shell`、`open`、`command`这三个项，其中只需要修改 `openfile`和`command`中的数据：
> - `openfile`：在创建新的字符串名为 `URL Protocol` 对应的数据可以自定义
> - `command`：修改默认数据设置为 `"程序文件路径" "%1"` 即可


---

定义 `openfile` 这个 Scheme，你可以在注册表内手动创建，也可以直接使用下面的注册表文件，导入注册表，文件内容如下：
[openfile.reg](https://www.yuque.com/attachments/yuque/0/2023/reg/10369700/1677150023790-f0edb694-e53e-45ac-ba56-a4224b1a4bd8.reg)
```
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\openfile]
"URL Protocol"="openfileProtocol"

[HKEY_CLASSES_ROOT\openfile\shell]

[HKEY_CLASSES_ROOT\openfile\shell\open]

[HKEY_CLASSES_ROOT\openfile\shell\open\command]
@="\"D:\\App\\Script\\openfile.exe\" \"%1\""
```

> 注意：使用时可以修改第 11 行的应用程序的文件路径，这里是唯一的将 URL Scheme 和应用程序关联在一起的地方，如果没有对应则无法调用程序。
默认设置的文件路径为 `D:\App\Script\openfile.exe`。如果你是小白，建议最好不要随便修改注册表的内容。

### 5. 脚本应用实现
我使用 Python 代码简单实现了，通过类似 `openfile:\\C:\Windows` 这样的参数格式，打开对应文件或文件夹的功能，并将其打包成 .exe 可执行文件，[GitHub 链接](https://github.com/weepwood/weepwood-openfile)。
代码处理获取到的 URL，将 URL 内的文件路径提取出来，然后使用 subprocess 调用资源管理器打开对应文件。
```python
import os
import subprocess
import sys
import re
from urllib.parse import unquote
from tkinter import messagebox

if len(sys.argv) < 2:
    messagebox.showinfo("Open File", "未指定文件路径")
    sys.exit(1)

file_path = sys.argv[1].encode('utf-8')
# 将 url 字符串进行解码
file_path = unquote(file_path)

# 去除字符串第一个 (:) 前的所有字符,并将前缀同一改成 (open:) 
file_path = "open:" + file_path.split(':',1)[1]

# 去除前缀 open:、open:/、open://、open:\、open:\\
regex = r"open:(?://|/|\\\\|\\)?"
file_path = re.sub(regex, "", file_path)
# 去除路径前后的（'、"、\、‘、’、“、”）会导致文件路径识别错误
file_path = file_path.strip("'\"\\‘’“”")
# 规范化路径
file_path = os.path.normpath(file_path)

# debugger
# print(sys.argv[1])
# print('----------------')
# print(file_path)

try:
    # 如果文件不存在，则抛出异常
    if not os.path.exists(file_path):
        raise FileNotFoundError
    # 使用 Windows 资源管理器打开文件
    subprocess.run(['explorer.exe', file_path])
except FileNotFoundError:
    # 文件不存在，弹出错误窗口并退出程序
    messagebox.showinfo("Open File", file_path + "\n文件或文件夹不存在")
    sys.exit(1)
```
```markdown
安装 pyinstaller
pip install pyinstaller

打包命令
pyinstaller --noconsole --windowed --onefile openfile.py
```
### 6. 其他方法推荐

如果你使用 [VSCode](https://code.visualstudio.com/) 开发，可以直接调用 VSCode 的 URL Scheme 打开指定文件夹下的项目文件
这里举两个例子，其中`<file_path>`、`<.git repository>` 替换成为对应文件路径和代码仓库：

- 打开本地文件链接：`vscode://file/<file_path>?windowId=_blank`，[测试链接](https://url.halo.wang/#vscode://file/D:\Project\Demo?windowId=_blank)
- Clone Git 项目链接：`vscode://vscode.git/clone?url=<.git repository>`，[测试链接](https://url.halo.wang/#vscode://vscode.git/clone?url=https://github.com/kelseyhightower/nocode.git)


也推荐大家尝试本地部署 [AList](https://github.com/alist-org/alist)，挂载云盘和本地存储，因为使用 Web GUI 每个文件都会生成对应的链接，使用体验也非常不错，具体可以查看 [AList 官方文档](https://alist.nn.ci/zh/)。

##   结尾
当然 URL Scheme 的玩法远不于此，你可以自行探索有关应用，或者调用自己编写一些程序。
同时，使用 URL Scheme 也需要注意安全问题，注意不要点击不可信来源的 Scheme 链接。
