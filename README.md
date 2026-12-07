# Descending Kunlun
A simple vertical scrolling key-collecting game.
![Alt text](1eb206ec-d323-4217-b06e-6d6c86f10e96.webp)
---
Scattered around the mountains from top to bottom lies multiple hidden keys scattered by a mischiveous monkey. Collect these keys and reach the opened gates to beat the game
-
Controls:
A and D to move left and right. Same for left and right arrow keys.
W, space, or arrow up to jump.
Enter in the menu to select.
Escape to exit game or exit tutorial.

Features: 
- Savepoints (i lied they actually dont save theyre more like checkpoints)
- Spikes (avoid these!!!! theyll send you back to your checkpoint)
- Hidden jades (theyre hiding in the trees looking at you)

Libraries used:
Nlohmann json to parse map data
Raylib library 
# macos installation:
Download descendkunlunmacos.zip from the latest release.

Open your Downloads folder and double-click the ZIP file to extract it.

Keep the game executable and its assets folder together in the same folder. Do not move the executable by itself.

If macOS prevents the game from opening because it cannot verify the developer, follow the instructions below.
# Opening the game on macos

# Monterey
Double-click the game executable.
When macOS displays a security warning, click Done or dismiss the warning.
Open the Apple menu and select System Preferences.
Open Security & Privacy.
Select the General tab.
Find the message indicating that the game was blocked from opening.
Select Open Anyway and confirm your choice.
Try opening the game again. If another confirmation appears, select Open.

# Newer versions
Try opening the game once and dismiss the security warning.
Open the Apple menu and select System Settings.
Navigate to Privacy & Security.
Scroll down to the Security section.
Find the message about the blocked game and select Open Anyway.
Confirm your choice and launch the game again.

# Compilation:

Have some sort of C++ compiler, and make sure youre using C++ 17+. (im using c++20) (this is on macos btw)
Cd to the directory of the games folder
run this command (youll need raylib installed first, e.g. `brew install raylib`):
 /usr/bin/clang++ src/main.cpp src/collision.cpp src/terrain.cpp -o game -std=c++17 -Wall -I. -I/opt/homebrew/include -L/opt/homebrew/lib -lraylib -framework OpenGL -framework Cocoa -framework IOKit -framework CoreVideo
Run the compiled game in your folder
#enjoy
