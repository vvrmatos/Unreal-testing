# Unreal Gold on a Mac: how to install it

My own notes, so I can do this again later. Written on 2026-12-29.

The game needs two things. The app alone is not enough.

## 1. The app (OldUnreal's patched Unreal)

1. Open https://github.com/OldUnreal/Unreal-testing/releases
2. Download the Mac build (the 227k pre-release has it; it is for Intel and Apple Silicon, macOS 10.9 or later, and OldUnreal calls it experimental).
3. Put the app in the Applications folder.

## 2. The game's own files (maps, sounds, textures, music)

1. Open https://github.com/OldUnreal/FullGameInstallers/releases
2. Go to "macOS Game Assets Installers" and open "Assets".
3. Download `OldUnreal-UnrealInstaller-macOS.zip`, unpack it and run it.
4. It downloads the original game's disc image and sets up the game's folder in
   `~/Library/Application Support/Unreal`.

## 3. Play

Start the app from Applications.

## If it says "Failed to enter Entry: Can't find file 'Entry'"

`Entry` is one of the game's maps. This error means step 2 was not done (or did not finish):
the app is there but the game's files are not. Run the installer from step 2 again.

## Settings

Renderer settings are in `~/Library/Application Support/Unreal/System/UnrealOSX.ini`.

Report problems to OldUnreal: https://github.com/OldUnreal/Unreal-testing/issues
