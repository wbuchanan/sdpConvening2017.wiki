# Got 99 problems and non-*nix operating systems could be one
If you're like @jsonbecker or I you typically work on some form of *nix (e.g., Unix, Linux, OSX [which is really a fork of BSD Unix with some other stuff added], etc...).  Installing [Git](https://git-scm.com) on these platforms is amazingly easy and painless because [Git](https://git-scm.com) was developed by [Linus Torvalds](https://en.wikipedia.org/wiki/Linus_Torvalds) to help manage the source code for the [linux kernel](https://en.wikipedia.org/wiki/Linux_kernel).  If you're working on a Windows machine, sometimes things can get a bit challenging.  But don't worry, we've got you covered. 

## Starting the Installation process

### Step 1
After downloading the appropriate installer from the [Git](https://git-scm.com) home page, right click on the `.exe` file and select `Run as Administrator`.  The first screen after that will look like this:

![Step 1](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation1.png)

### Step 2
Select the location where you'll install [Git](https://git-scm.com) on the machine

![Step 2](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation2.png)

### Step 3
Choose which components to install.  The defaults will be fine, but if you want a Desktop icon you would need to click where you see :

- [ ] Additional Icons
    - [ ]  On the Desktop

![Step 3](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation3.png)

### Step 4
Choose your own Start menu directory name, use the default, or don't create a start menu directory.  Again, the defaults are fine.

![Step 4](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation4.png)

### Step 5
The default option here `Use Git from the Windows Command Prompt` will be fine.  You could use the last option `Use Git and optional Unix tools from the Windows Command Prompt` as well, but I'd check with one of your IT people to ask about the what the warning message could mean on your machine.

![Step 5](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation5.png)

### Step 6
Again, I used the default installation option/setting.  It would definitely be good to connect with your IT staff to find out if the `Use the native Windows Secure Channel library` would be the better option to use at your organization.  

![Step 6](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation6.png)

### Step 7
This will allow you to avoid having to deal with the difference between string encodings on Windows and *nix-based operating systems.  Basically, it will help to make sure that anytime anyone hits the enter/return key when writing code in the file that it gets interpretted consistently across computer platforms.

![Step 7](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation7.png)

### Step 8
This just sets the default command line terminal to use.  If you want to make your life easier, avoid using the Windows default console.  If you have Windows 10, you can enable developer mode and it will install a bash terminal for you (_Disclaimer: I'm only aware of this feature existing and cannot say anything about the quality of the feature since I don't use any machines that run Windows._)

![Step 8](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation8.png)

### Step 9
When you first see this screen it will have :

- [ ] Enable symbolic links

You'll definitely want to :

- [x] Enable symbolic links

Symbolic links are the *nix equivalent of shortcuts.  They point at the true location of a file on your system, but allow you to reference the file in other locations without having to copy the data.

![Step 9](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation9.png)

### Step 10
This last step assumes you've already cloned the repository and run the configuration settings that @jsonbecker suggested.  

```
# Clone the repository
git clone https://github.com/wbuchanan/sdpConvening2017

# Check out the branch containing the .gitignore template
git checkout conventions

# Give the owner of the file executable permissions on the shell script
chmod o+x gitIgnoreTest.sh

# Run the shell script (in Git Bash)
./gitIgnoreTest.sh
```

![Step 10](https://github.com/wbuchanan/sdpConvening2017/blob/gitIgnoreConfigTest/img/gitWindowsInstallation10.png)
