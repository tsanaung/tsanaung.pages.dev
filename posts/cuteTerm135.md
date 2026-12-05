# 🚀 cuteTerm v1.3.5 Released – Integration Release

cuteTerm ရဲ့ Version အသစ် **v1.3.5 – Integration Release** ကို ထုတ်ဝေလိုက်ပါပြီ။ ဒီ Release မှာ အသုံးပြုရတာ ပိုမိုအဆင်ပြေစေမယ့် Quality-of-Life Improvements တွေအပြင် Windows နဲ့ ပိုမိုနီးကပ်စွာ ချိတ်ဆက်အသုံးပြုနိုင်မယ့် Feature အသစ်တွေကို ထည့်သွင်းပေးထားပါတယ်။

အထူးသဖြင့် Native Window Resizing, Command History Navigation နဲ့ Windows Explorer Integration တို့ဟာ ဒီ Version ရဲ့ အဓိက Feature အသစ်တွေ ဖြစ်ပါတယ်။

## ✨ What's New in v1.3.5?

### 1. 🖱️ Native Window Resizing

Frameless Window ဖြစ်ပေမယ့် Window Size ကို လွတ်လပ်စွာ ပြောင်းလဲနိုင်ပါပြီ။

Windows ရဲ့ Native `WM_NCHITTEST` Message ကို အသုံးပြုပြီး Window ရဲ့ Edge နဲ့ Corner တွေကနေ Resize လုပ်နိုင်အောင် ပြုလုပ်ထားပါတယ်။

- Window ရဲ့ ဘယ်၊ ညာ၊ အပေါ်၊ အောက် Edge တွေကနေ Resize လုပ်နိုင်ခြင်း။
- Window Corner တွေကနေ Direction နှစ်မျိုးဖြင့် တစ်ပြိုင်နက် Resize လုပ်နိုင်ခြင်း။
- Border ပေါ် Mouse တင်လိုက်တာနဲ့ Resize Cursor အလိုအလျောက် ပြောင်းလဲပေးခြင်း။
- Acrylic Blur Effect အသုံးပြုထားချိန်မှာလည်း Flickering နဲ့ Visual Artifacts များမရှိဘဲ အလုပ်လုပ်ခြင်း။
- Window ကို Maximize လုပ်ထားချိန်တွင် Resize Handle များ အလိုအလျောက် ပိတ်ပေးခြင်း။

### 2. 📜 Command History Navigation

Terminal အသုံးပြုတဲ့အခါ အရင်ရိုက်ခဲ့တဲ့ Command တွေကို ပြန်အသုံးပြုနိုင်ဖို့ Command History Feature ကို ထည့်သွင်းပေးထားပါတယ်။

Keyboard ရဲ့ `↑` နဲ့ `↓` Arrow Keys တွေကို အသုံးပြုပြီး အရင် Command တွေကို ပြန်ခေါ်ယူနိုင်ပါပြီ။

**Features:**
- `↑` – Previous Command
- `↓` – Next Command
- Tab တစ်ခုစီအတွက် သီးခြား Command History သိမ်းဆည်းပေးခြင်း။
- ထပ်နေတဲ့ Command များကို အလိုအလျောက် ကျော်ပေးခြင်း။
- နောက်ဆုံး Command ကို ကျော်ပြီး `↓` နှိပ်ပါက Input Field ကို ရှင်းလင်းပေးခြင်း။
- Unix Command (`ls`, `cd`) နဲ့ PowerShell Command နှစ်မျိုးလုံး အသုံးပြုနိုင်ခြင်း။
- History Navigation ပြုလုပ်စဉ် Cursor Position ကို ထိန်းသိမ်းပေးခြင်း။

### 3. 🪟 Windows Explorer Integration (New!)

ဒီ Release ရဲ့ အထူးခြားဆုံး Feature အသစ် ဖြစ်ပါတယ်။

cuteTerm ကို Windows Explorer နဲ့ တိုက်ရိုက် ချိတ်ဆက်အသုံးပြုနိုင်ပါပြီ။

Right-click Context Menu မှာ `Open with cuteTerm` ကို ထည့်သွင်းနိုင်သလို Text File တွေအတွက် Default Program အဖြစ်လည်း သတ်မှတ်နိုင်ပါတယ်။

**New Tool: `cuteTerm_Register.exe`**

Integration ပြုလုပ်ဖို့အတွက် သီးခြား GUI Tool တစ်ခုကို Installer ထဲမှာ ထည့်သွင်းပေးထားပါတယ်။

Terminal Command တွေ ရိုက်စရာမလိုဘဲ GUI ကနေတစ်ဆင့် Integration Setting တွေကို အလွယ်တကူ ပြင်ဆင်နိုင်ပါတယ်။

**Available Integration Options**

📂 **Right-Click Menu**
- Folder ပေါ်မှာ Right-click နှိပ်ပြီး `Open with cuteTerm` ကို အသုံးပြုနိုင်ခြင်း။
- Desktop Background Context Menu မှာလည်း cuteTerm ကို ထည့်သွင်းနိုင်ခြင်း။

📄 **Default Program Association**

အောက်ပါ File Extension တွေကို cuteTerm နဲ့ ချိတ်ဆက်သတ်မှတ်နိုင်ပါတယ်။

`.txt`, `.py`, `.md`, `.json`, `.log`, `.ini`, `.cfg`, `.bat`, `.ps1`

**Integration ပြုလုပ်နည်း**

1. cuteTerm v1.3.5 (သို့မဟုတ် နောက်ပိုင်း Version) ကို Install လုပ်ပါ။
2. Start Menu မှ `cuteTerm Integration Tool` ကို ဖွင့်ပါ။
3. Right-click နှိပ်ပြီး `Run as administrator` ကို ရွေးချယ်ပါ။
4. အသုံးပြုလိုတဲ့ Integration Options တွေကို Check လုပ်ပါ။
5. `Apply Changes` ကို နှိပ်ပါ။

ပြီးပါပြီ။ Context Menu မှာ ချက်ချင်းမပေါ်သေးရင် Windows Explorer ကို Restart လုပ်ပေးပါ။

## 🐛 Bug Fixes & Improvements

ဒီ Version မှာ အောက်ပါ Bug တွေကိုလည်း ပြင်ဆင်ထားပါတယ်။

| Issue | Fix |
|---|---|
| `ls -l` မှာ PowerShell Parameter Error ဖြစ်ခြင်း | `Get-ChildItem` နဲ့ `Format-List` ကို အသုံးပြုပြီး မှန်ကန်စွာ Translate လုပ်ပေးခြင်း |
| `ls -a` မှာ Ambiguous Parameter Error ဖြစ်ခြင်း | `Get-ChildItem -Force` အဖြစ် မှန်ကန်စွာ Mapping လုပ်ပေးခြင်း |
| Tab Key နှိပ်တဲ့အခါ Auto-complete အလုပ်မလုပ်ခြင်း | Keyboard Event Handling ကို ပြင်ဆင်ထားခြင်း |
| `Ctrl+C` က Running Process ကို မရပ်ဘဲ Text Copy ဖြစ်နေခြင်း | Running Command ကို မှန်ကန်စွာ Terminate လုပ်ပေးခြင်း |
| Frameless Window ကို Resize မလုပ်နိုင်ခြင်း | Native `WM_NCHITTEST` Handler ထည့်သွင်းခြင်း |
| `ctypes.Structure` Abstract Class Error | သက်ဆိုင်ရာ Structure များကို မှန်ကန်စွာ သတ်မှတ်ခြင်း |

## ⌨️ Keyboard Shortcuts

v1.3.5 မှာ အသုံးပြုနိုင်တဲ့ Keyboard Shortcuts တွေကတော့ -

| Shortcut | Action |
|---|---|
| `Ctrl + T` | New Tab |
| `Ctrl + Shift + N` | New Window |
| `Ctrl + W` | Close Current Tab |
| `Ctrl + L` | Clear Screen |
| `Ctrl + C` | Stop/Terminate Running Command |
| `Ctrl + Shift + C` | Copy Selected Text |
| `Tab` | Auto-complete Command/Path |
| `↑ / ↓` | Navigate Command History (New) |
| `settings` | Open Settings Window |
| `exit` | Close Current Tab |

## 📦 Installation & Upgrade

**New Installation**

`cuteTerm_Setup_v1.3.5.exe` ကို Download လုပ်ပြီး ပုံမှန်အတိုင်း Install လုပ်နိုင်ပါတယ်။

Installer ထဲမှာ အောက်ပါ Files တွေ ပါဝင်ပါတယ်။

- `cuteTerm.exe` – Main Terminal Application
- `cuteTerm_Register.exe` – Windows Integration Tool
- `cuteTerm.ico` – Application Icon

**Upgrade from v1.3.x**

ယခင် Version အသုံးပြုနေသူတွေအနေနဲ့ အောက်ပါအတိုင်း Upgrade လုပ်နိုင်ပါတယ်။

1. Control Panel မှတစ်ဆင့် ယခင် Version ကို Uninstall လုပ်ပါ။
2. `cuteTerm_Setup_v1.3.5.exe` ကို Install လုပ်ပါ။
3. ယခင်အသုံးပြုခဲ့တဲ့ Settings တွေကို အလိုအလျောက် ထိန်းသိမ်းပေးမှာဖြစ်ပါတယ်။

Settings File: `~/.cuteterm/settings.json`

**Portable Version**

Installation မလုပ်ဘဲ အသုံးပြုလိုသူတွေအတွက် `cuteTerm.exe` ကို Download လုပ်ပြီး တိုက်ရိုက် Run နိုင်ပါတယ်။

Portable Version ရဲ့ Settings တွေကို `%USERPROFILE%\.cuteterm\` မှာ သိမ်းဆည်းပေးပါတယ်။

## ⚠️ Known Issues

လက်ရှိ Version မှာ သိရှိထားတဲ့ Limitations အချို့လည်း ရှိနေပါသေးတယ်။

- Windows Explorer Context Menu ပြောင်းလဲမှုတွေ ချက်ချင်းမပေါ်လာပါက Explorer ကို Restart လုပ်ပေးဖို့ လိုအပ်နိုင်ပါတယ်။
- Windows 10 (Pre-1903) မှာ Acrylic Blur Effect အစား Solid Color ကို အသုံးပြုပါမယ်။
- Command History ကို လက်ရှိ Session အတွင်းမှာသာ သိမ်းဆည်းထားပါတယ်။ Application ပိတ်လိုက်ပါက History ပျောက်သွားပါမယ်။ (v1.4 မှာ ထည့်သွင်းရန် စီစဉ်ထားပါတယ်။)
- Auto-complete မှာ Built-in List ထဲမပါဝင်သေးတဲ့ PowerShell Cmdlets တွေကို လက်ရှိ Support မလုပ်သေးပါဘူး။

## ❤️ What's Next?

cuteTerm ကို ပိုမိုကောင်းမွန်တဲ့ Terminal Experience တစ်ခုဖြစ်လာစေဖို့ ဆက်လက်တိုးတက်အောင် ပြုလုပ်နေပါတယ်။

ဒီ Version မှာ ပါဝင်လာတဲ့ Feature တွေဟာ နေ့စဉ် Terminal အသုံးပြုမှုကို ပိုမိုလွယ်ကူစေဖို့ ရည်ရွယ်ထားတာဖြစ်ပါတယ်။

Bug တွေ့ရှိပါက GitHub Issues မှာ Report လုပ်နိုင်သလို Feature အသစ်တွေကိုလည်း အကြံပြုနိုင်ပါတယ်။

## 🙏 Acknowledgements

cuteTerm ကို တည်ဆောက်ရာမှာ Code Architecture, Debugging နဲ့ Feature Implementation ပိုင်းတွေကို ကူညီပေးခဲ့တဲ့ **Qwen (Large Language Model)** ကိုလည်း ကျေးဇူးတင်ပါတယ်။

ထို့အပြင် Bug တွေကို Report လုပ်ပေးခဲ့ကြသူများနဲ့ Feature အသစ်တွေ အကြံပြုပေးခဲ့ကြသူအားလုံးကိုလည်း အထူးကျေးဇူးတင်ပါတယ်။

**Developed by Tsan Aung**

Made with ❤️ by Qwen in Myanmar 🇲🇲

---

## [🔗 Download cuteTerm v1.3.5](https://github.com/tsanaung/cuteTerm/releases/download/v1.3.5/cuteTerm_Setup_v1.3.5.exe)

[Release](https://github.com/tsanaung/cuteTerm/releases/) အသစ်ကို အခုပဲ Download ရယူပြီး အသုံးပြုကြည့်နိုင်ပါပြီ။

**GitHub Release:** cuteTerm v1.3.5 – Integration Release

⭐ အသုံးဝင်တယ်ဆိုရင် GitHub Repository ကို Star ပေးခဲ့ဖို့လည်း မမေ့ပါနဲ့။

Thank you for using cuteTerm!
