win64.exe (64-bit, in my case Eclipse Oxygen).
 Download Kura Developer's Workspace from https://www.eclipse.org/kura/downloads.php. In my case it was user_workspace_archive_3.1.0.zip file.

![](https://cpsgit.cs.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/uploads/36d0cb386338945cd228dfb3c213a722/Capture2.PNG)
Everything starts here: http://eclipse.github.io/kura/dev/kura-setup.html.

Below are my steps for quick environment setup.
![](https://ibb.co/kFZ1H8)

 Download JDK from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html. Important - I've chosen version 1.8 because the same version was running on Raspbian. If on developer's machine there is JDK 1.9 and on Raspbian 1.8 - bundles will not be loaded!
 Download Eclipse IDE from https://www.eclipse.org/downloads/download.php?file=/oomph/epp/oxygen/R/eclipse-inst-win64.exe (64-bit, in my case Eclipse Oxygen).
 Download Kura Developer's Workspace from https://www.eclipse.org/kura/downloads.php. In my case it was user_workspace_archive_3.1.0.zip file.


To keep everything in one place I created the folder "vicinity" (can be found in attachment here or in git repo), where I copied folder with eclipse IDE and created folder for storing Eclipse workspace. So the structure is:

vicinity\
vicinity\eclipse
vicinity\kura-ws

 Install git if it's not installed, go to vicinity\ folder and clone vicinity-adapter-UNIKL-Kura repository there, so the structure looks like this:
If locations do not indicate an error anymore, click on "Set as Active Target Platform" (Right upper corner):

![](C:\Users\uwiringi\Desktop\Captur4e.JPG)


Theoretically now the workspace is ready for Eclipse Kura Development, but for VICINITY there is also REST API needed. How to configure it read here: https://cpsgit.informatik.uni-kl.de/VICINITY/vicinity-adapter-UNIKL-Kura/wikis/Eclipse-Kura-with-Jersey

vicinity\
vicinity\eclipse
vicinity\kura-ws
vicinity\vicinity-adapter-UNIKL-Kura