- [Memory](#memory)
    - [More allocated RAM recommended/required](#more-allocated-ram-recommendedrequired)
    - [Less allocated RAM recommended/required](#less-allocated-ram-recommendedrequired)
- [Java](#java)
    - [64bit Java recommended/required](#64bit-java-recommendedrequired)
    - [Java x or older recommended/required](#java-x-or-older-recommendedrequired)
    - [Java x+ recommended/required](#java-x-recommendedrequired)
- [Troubleshooting](#troubleshooting)
    - [The version I need is not showing up in the dropdown](#the-version-i-need-is-not-showing-up-in-the-dropdown)
    - [What version of Java do I need?](#what-version-of-java-do-i-need)
    - [How to get Java](#how-to-get-java)
        - [Java 8, 11 or 16](#java-8-11-or-16)
        - [Java 12, 13, 14 or 15](#java-12-13-14-or-15)

# Memory

![](https://raw.githubusercontent.com/zlepper/itlt/gh-pages/docs/guides/multimc/memory.png)

Step 1) Select the modpack you want to edit

Step 2) Click "Edit Instance" on the right

Step 3) Click "Settings" on the left of the window that pops up

Step 4) Click on the "Java" tab if not already selected

Step 5) Make sure that the "Memory" checkbox is checked

## More allocated RAM recommended/required

Follow steps 1 through 5 [here](#memory)

Step 6) Change both the "Minimum memory allocation" and "Maximum memory allocation" to a *higher* number. The minimum and maximum should be the same number for best performance.

Tip: 1GB = 1024MB. For example, for 2GB it's 2 * 1024 = 2048MB.

If you can't go higher than 1GB, [you need 64bit Java](#64bit-java-recommendedrequired).

## Less allocated RAM recommended/required

Follow steps 1 through 5 [here](#memory)

Step 6) Change both the "Minimum memory allocation" and "Maximum memory allocation" to a *lower* number. The minimum and maximum should be the same number for best performance.

Tip: 1GB = 1024MB. For example, for 2GB it's 2 * 1024 = 2048MB.

# Java

![](https://raw.githubusercontent.com/zlepper/itlt/gh-pages/docs/guides/multimc/java.png)

Step 1) Select the modpack you want to edit

Step 2) Click "Edit Instance" on the right

Step 3) Click "Settings" on the left of the window that pops up

Step 4) Click on the "Java" tab if not already selected

Step 5) Make sure that the "Java installation" checkbox is checked

Step 6a) Click "Auto-detect..."

Step 7) **Only if using Minecraft 1.16.5 *and* Java 16**: Check the "Java arguments" checkbox and then copy and paste this into the textfield below it: `-XX:+IgnoreUnrecognizedVMOptions --add-exports=java.base/sun.security.util=ALL-UNNAMED --add-opens=java.base/java.util.jar=ALL-UNNAMED`

## 64bit Java recommended/required

Follow steps 1 through 6a [here](#java).

Step 6b) Select a version that has the architecture column listed as "64"

If you can't see one with "64", go to the [troubleshooting section](#troubleshooting).

## Java x or older recommended/required

Follow steps 1 through 6a [here](#java).

Step 6b) Select a version that is version x or older

**Example**: if it says it wants "Java 14 or older" then pick one from the list that is version 14 or lower. If it says "Java 8 or older", pick one that is version 1.8 or lower.

If you can't see the version you need, go to the [troubleshooting section](#troubleshooting).

## Java x+ recommended/required

Follow steps 1 through 3a [here](#java).

Step 6b) Select a version that is version x or newer

**Example**: if it says it wants "Java 11+" then pick one from the list that is version 11 or higher. If it says "Java 8 or newer", pick one that is version 1.8 or 9/10/11/12/etc...

If you can't see the version you need, go to the [troubleshooting section](#troubleshooting).

# Troubleshooting

## The version I need is not showing up in the list

First, make sure you've downloaded and installed the version you need in the ["How to get Java"](#how-to-get-java) section

![](https://raw.githubusercontent.com/zlepper/itlt/gh-pages/docs/guides/multimc/java2.png)

Step 1) Select the modpack you want to edit

Step 2) Click "Edit Instance" on the right

Step 3) Click "Settings" on the left of the window that pops up

Step 4) Click on the "Java" tab if not already selected

Step 5) Make sure that the "Java installation" checkbox is checked

Step 6a) Click on the "Browse..." button

Step 6b) Click on "This PC" -> "Local Disk (C:)" (or where you installed Java) -> "Program Files" -> "AdoptOpenJDK" or "Eclipse Foundation" or "Zulu" -> (the version you want to add) -> "bin" -> "javaw.exe" and click on "Open"

Step 7) Click the "Test" button. If successful, check that the "Java version reported" is the version you expect and that the "Platform reported" contains the number 64.

The textbox under the "Java installation" checkbox should now be filled with the version you selected.

## What version of Java do I need?

The error/warning message should tell you, for example:

![](https://github.com/zlepper/itlt/raw/gh-pages/docs/guides/itlt/min-java-ver-warning-example.png)

If it just says "64bit Java" but doesn't say the version, assume the same version as you're currently using.

If the game won't start at all, check that you started it with a supported version:

| Minecraft version | Minimum supported Java version | Maximum supported Java version |
| ----------------- | ------------------------------ | ------------------------------ |
| 1.17              | 16                             | ?                              |
| 1.16.5            | 8                              | 16*                            |
| 1.16.4            | 8                              | 15                             |
| 1.15-1.16.3       | 8                              | 14                             |
| 1.13-1.14         | 8                              | 10                             |
| 1.12              | 8                              | 8                              |
| 1.5-1.11          | 6                              | 8                              |
| 1.4 and older     | 6                              | 7                              |

*Needs custom Java args to run on Java 16 - see step 7 of the [Java section](#java). Works out of the box with Java 15.

## How to get Java

### Windows

Step 1) Press `Win` + ``` ` ``` or open Windows Terminal

*Tip: The ``` ` ``` key is usually on the top left of your keyboard, under the `Esc` key.*

Step 2) Type `WinGet install --exact (package)` and hit enter, replacing the `(package)` at the end with the version of Java you want:

| Java version | Package                      |
| ------------ | ---------------------------- |
| 17           | `EclipseAdoptium.Temurin.17` |
| 16           | `EclipseAdoptium.Temurin.16` |
| 15           | `AdoptOpenJDK.OpenJDK.15`    |
| 14           | `AdoptOpenJDK.OpenJDK.14`    |
| 11           | `EclipseAdoptium.Temurin.11` |
| 8            | `EclipseAdoptium.Temurin.8`  |
| 7            | `Azul.Zulu.7`                |

**Example**: to install Java 11, run `WinGet install --exact EclipseAdoptium.Temurin.11`

Step 3) Press `Win` + ``` ` ``` again or close Windows Terminal

### macOS

Click [here](https://www.azul.com/downloads/?os=macos&package=jdk&show-old-builds=true#download-openjdk) to go to the Java download page for macOS

Step 1) Choose the version of Java you need

Step 2) For the architecture dropdown, select "x86 64-bit" for Intel Macs and "ARM 64-bit" for Apple Silicon Macs (such as the Apple M1)

*Tip: If you're using an Apple Silicon Mac and can't find or select an "ARM 64-bit" architecture for your chosen Java version, use the "x86 64-bit" instead and rely on Rosetta 2*

Step 3) Download the first `.dmg` at the top of the list and install it

### Linux

Use your preferred package manager to install the version of Java you need for your distro. Further details are omitted due to the large variety of Linux distros that each have their own separate ways of doing things.