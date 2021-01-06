# .PKG documentation
## Table of Contents
- Intro
- Functions
- More

## Intro
Xpm installs packages using .PKG files, These files contain metadata for the package. an example:
```
# Comments start with a #
# Everything is ran top to bottom, 
# so add your BUILD=() to the top.

BUILD=(https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v7.9.1/npp.7.9.1.portable.zip)
META-NAME=(notepad++)
META-AUTHOR=(donho)
META-DESC=(Simple notepad replacement for windows.)
META-LICENSE=(GPLv2)
HOOKS=(none)
```
## Functions
- `BUILD` is the location of the package, an example: `BUILD=(https://xpm.pagekite.me/packages/firefox.zip)`
- `META-NAME` is the name of a package, an example: `META-NAME=(firefox)` Keeping these lowercase make everything easier.  
- `META-AUTHOR` is the author of a package, an example: `META-AUTHOR=(mozilla)`  
- `META-DESC` is a description of a package, an example: `META-DESC=(A web browser for windows.)`  
- `META-LICENSE` is the license for a package, an example: `META-LICENSE=(GPLv2)`  
- `HOOKS` are special attributes to a package, an example: `HOOKS=(skipstartmenu)` If there are more than one, divide them by spaces.  
- `ADD-ENV-VAR` is a special function to create a path variable in the directory of the package. An example: `ADD-ENV-VAR=(.\bin\)`
## Extra
Lots more will be coming to the .PKG parser later on. For now this is fine.