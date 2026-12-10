# Hi, I'm Michal

**C# / .NET developer** building mod loaders and runtime tooling for Unity games, on the low-level side of .NET.  
Software development student (MBO) in the Netherlands, writing C# for 6+ years, and open to internships.

**Portfolio:** [sxxr0.github.io](https://sxxr0.github.io) · **Email:** [sxxr0dev@gmail.com](mailto:sxxr0dev@gmail.com)

85 merged pull requests · 5 years in Unity modding · 6+ years of C#

---

## Projects

### [Lustral](https://github.com/LustralTeam/Lustral) · own project, 2026 – now
A mod loader for Unity games that I'm building from scratch. Players put it in a game's folder, and it loads their mods when the game starts, on Mono and IL2CPP games alike.

I started Lustral after four years of working on MelonLoader, to solve problems the existing loaders leave to modders and players: mods that conflict over shared libraries, broken patches that only show up when the game launches, and mod projects that have to be set up by hand. The first release, v0.1.0, is out for early testing.

- **Native loader in C++.** On IL2CPP games it calls `coreclr_initialize` directly instead of going through hostfxr, so it controls every runtime setting and needs no `runtimeconfig.json`.
- **Interop generated on the player's machine** with Cpp2IL and Il2CppInterop V2, with the Unity APIs that IL2CPP builds strip out restored.
- **One `AssemblyLoadContext` per mod** on IL2CPP, so two mods can ship different versions of the same library.
- **Dependencies and updates:** version ranges, optional dependencies and incompatibilities, plus automatic updates from GitHub releases or JSON feeds that roll back when an update fails.
- **Tooling for modders:** an MSBuild SDK and `dotnet new` template that find the game, reference its assemblies and deploy the mod on every build, plus Roslyn analyzers that check Harmony patches against the game's code at compile time.
- **Crash reports** that name the mods involved, unit and end-to-end tests, and CI and releases on GitHub Actions.

Built with C#, C++, .NET 10, MSBuild, Roslyn and CMake · [Documentation](https://lustralteam.github.io/Lustral.Docs/) · [Release v0.1.0](https://github.com/LustralTeam/Lustral/releases/tag/v0.1.0)

### [MelonLoader](https://github.com/LavaGang/MelonLoader) · contributor, 2021 – 2025
A widely used mod loader for Unity games, with more than 4,000 stars on GitHub. I contributed to it for four years on my previous account, [@slxdy](https://github.com/slxdy): 57 merged pull requests across the loader, its installer, its wiki and its Unity libraries. Every contribution was written by hand, without any AI tools.

- **Bootstrap rewrite:** rewrote the native bootstrap from Rust to C# compiled with NativeAOT, so the loader is one language down to its native entry point ([#778](https://github.com/LavaGang/MelonLoader/pull/778))
- **New installer:** rebuilt the official installer from scratch in Avalonia, replacing the WinForms version, with automatic game detection ([MelonLoader.Installer#19](https://github.com/LavaGang/MelonLoader.Installer/pull/19)), then added Linux support and a new auto-updater ([#25](https://github.com/LavaGang/MelonLoader.Installer/pull/25), [#26](https://github.com/LavaGang/MelonLoader.Installer/pull/26))
- **Config file:** replaced command-line launch options with a config file ([#832](https://github.com/LavaGang/MelonLoader/pull/832))
- **Also:** 11 pull requests to the [MelonWiki](https://github.com/LavaGang/MelonWiki/pulls?q=is%3Apr+author%3Aslxdy) docs, and the CI pipeline behind [MelonLoader.UnityDependencies](https://github.com/LavaGang/MelonLoader.UnityDependencies)

My pull requests: [MelonLoader](https://github.com/LavaGang/MelonLoader/pulls?q=is%3Apr+author%3Aslxdy) · [MelonLoader.Installer](https://github.com/LavaGang/MelonLoader.Installer/pulls?q=is%3Apr+author%3Aslxdy)

### [Il2CppInterop](https://github.com/BepInEx/Il2CppInterop) · contributor, 2024 – now
The library that lets C# mods run inside IL2CPP games, where Unity has compiled the game's code to C++. BepInEx and MelonLoader both use it. 28 merged pull requests: 4 in the main repository and 24 in the [V2 rewrite](https://github.com/ds5678/Il2CppInterop/tree/v2-rewrite).

I help with the V2 rewrite mainly because of Lustral: its IL2CPP support is built on V2, so improving V2 directly improves Lustral. Most of that work is about injected types: C# classes that a mod registers with the game's runtime, so Unity treats them like its own.

- Fixed a major memory leak in the assembly generator ([BepInEx/Il2CppInterop#193](https://github.com/BepInEx/Il2CppInterop/pull/193))
- Set the type hierarchy of injected classes, so IL2CPP knows what they derive from ([#25](https://github.com/ds5678/Il2CppInterop/pull/25))
- Fixed the vtable and interface layout of injected types, so virtual and interface calls from native code reach the right method ([#36](https://github.com/ds5678/Il2CppInterop/pull/36))
- Made injected objects work with IL2CPP's garbage collector: it can now find their references, and stores go through its write barrier ([#23](https://github.com/ds5678/Il2CppInterop/pull/23), [#24](https://github.com/ds5678/Il2CppInterop/pull/24))

My pull requests: [main repository](https://github.com/BepInEx/Il2CppInterop/pulls?q=is%3Apr+author%3Aslxdy) · [V2 rewrite](https://github.com/ds5678/Il2CppInterop/pulls?q=is%3Apr+author%3Asxxr0)

---

## How I work

Most of my code has gone into open source, through pull requests and code review, so I'm used to explaining my changes to other developers. Until 2026 I wrote all my code without AI. Now I use AI tools to work faster and try out more ideas, and I review and test every change myself.

## Toolbox

**Languages:** C# · C++  
**Web (school level):** HTML/CSS · JavaScript · PHP · SQL  
**.NET:** .NET 6–10 · .NET Framework 3.5–4.8 · MSBuild SDKs · Roslyn analyzers · xUnit  
**Runtime & low-level:** CoreCLR & Mono hosting · NativeAOT · AssemblyLoadContext · IL (Mono.Cecil, AsmResolver) · x86-64 reverse engineering  
**Unity modding:** IL2CPP & Mono internals · Il2CppInterop · Cpp2IL · HarmonyX  
**Desktop:** Avalonia · WPF  
**Build & CI:** CMake · GitHub Actions  
**OS:** Windows · Linux (basic, mainly Debian-based)

---

**Portfolio:** [sxxr0.github.io](https://sxxr0.github.io) · **Email:** [sxxr0dev@gmail.com](mailto:sxxr0dev@gmail.com)
