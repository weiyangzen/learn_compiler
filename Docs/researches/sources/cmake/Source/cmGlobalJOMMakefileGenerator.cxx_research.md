# Research: sources/cmake/Source/cmGlobalJOMMakefileGenerator.cxx

## Purpose
`cmGlobalJOMMakefileGenerator.cxx` implements the JOM-specific adjustments on top of the Unix-makefile-style generator base. Its main role is to configure the environment as Windows/NMake-like, select the right helper module for finding JOM, and shape native build commands to match JOM's default-parallel behavior.

## Important APIs/Data Structures
- The constructor sets generator behavior flags inherited from `cmGlobalUnixMakefileGenerator3`: `FindMakeProgramFile`, `ForceUnixPaths`, `ToolSupportsColor`, `UseLinkScript`, `DefineWindowsNULL`, `PassMakeflags`, `UnixCD`, and `MakeSilentFlag`.
- `EnableLanguage` seeds `CMAKE_GENERATOR_CC` and `CMAKE_GENERATOR_CXX` with `cl`.
- `PrintCompilerAdvice` emits a Visual Studio command-prompt specific diagnostic for missing `cl`.
- `GenerateBuildCommand` prepends the silent flag and normalizes the jobs parameter before delegating to the Unix makefile generator base.

## Control Flow
- Construction marks the global `cmState` as `WindowsShell` and `NMake`, aligning downstream compiler/tool logic with the Microsoft command-shell model even though the executable is JOM.
- `EnableLanguage` sets default compiler names before calling the inherited language-enablement flow, ensuring compiler discovery starts from Visual C++ expectations.
- `GenerateBuildCommand` always includes `/nologo`, appends caller-supplied make options, and suppresses explicit `-j` emission when the caller requested CMake's default parallel level because JOM already builds in parallel by default.

## Dependencies
- Relies on `cmGlobalUnixMakefileGenerator3` for almost all generation and build-command mechanics.
- Uses `cmState` to publish shell/tool mode bits and `cmMakefile` for cache/definition writes.
- Depends on the generic `cmake` parallel-build constants for interpreting `jobs`.

## Integration Points
- Users selecting the `NMake Makefiles JOM` generator get the same high-level CMake behavior as other makefile generators, but build invocation is routed through this file's command-shaping logic.
- Compiler discovery integrates with Visual C++ by default through the seeded `cl` definitions and custom advice message.
- The factory pattern declared in the header uses this implementation for documentation and native build command behavior.

## Risks
- The generator assumes JOM should be treated largely like NMake; if JOM diverges in flag semantics or environment handling, inherited NMake-oriented settings could become stale.
- Explicitly discarding the default parallel level depends on JOM continuing to parallelize automatically; if upstream JOM behavior changes, CMake would underutilize available concurrency.
- The compiler-advice path is specific to C and CXX, so mixed-language environments may surface less tailored diagnostics.

## Test/Build Signals
- Configuration should set `CMAKE_GENERATOR_CC` and `CMAKE_GENERATOR_CXX` to `cl` unless the user overrides them.
- Native build commands should contain `/nologo`, preserve user-supplied options, and omit explicit parallel flags for the default-parallel case.
- Missing `cl` availability in the environment should trigger the specialized Visual Studio command-prompt advice text.
