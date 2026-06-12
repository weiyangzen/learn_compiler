# Research: sources/cmake/Source/cmGlobalVisualStudio12Generator.cxx

## Purpose
Implements Visual Studio 12 specific behavior on top of the VS11 generator. The file mainly adapts toolset parsing and Windows Phone/Store SDK detection for VS 2013-era toolchains.

## Important APIs/Data Structures
- `cmGlobalVisualStudio12Generator::ProcessGeneratorToolsetField` accepts `host=x64`, `host=x86`, and `host=ARM64`, storing the choice in `GeneratorToolsetHostArchitecture`.
- `InitializeWindowsPhone` and `InitializeWindowsStore` validate whether the requested `SystemVersion` can be supported and emit fatal configuration diagnostics otherwise.
- `SelectWindowsPhoneToolset` chooses `v120_wp81` for Windows Phone 8.1 when both phone and desktop toolsets are installed.
- `SelectWindowsStoreToolset` chooses `v120` for Windows Store 8.1 under the same two-prerequisite model.
- `IsWindowsDesktopToolsetInstalled`, `IsWindowsPhoneToolsetInstalled`, and `IsWindowsStoreToolsetInstalled` query registry keys to detect installed SDK components.

## Control Flow
Generator setup first parses any toolset fields. If a `host=` field is present and valid, the generator records it locally; otherwise parsing falls back to the VS11 implementation. During Windows Phone or Store initialization, the generator asks the matching `Select...Toolset` helper to fill `DefaultPlatformToolset`. If selection fails, the code emits a fatal error tailored to whether the failure came from an unsupported `SystemVersion` or from missing SDK/toolset prerequisites.

## Dependencies
- Depends on the VS11 generator base class for fallback toolset parsing and pre-8.1 platform handling.
- Uses `cmMakefile` for fatal diagnostics, `cmSystemTools` for registry access, and `cmStringAlgorithms` helpers such as `cmStrCat`.
- Uses `cmext/string_view` literals for concise string comparisons.

## Integration Points
- The selected toolset string feeds later project-file emission through inherited Visual Studio generator state.
- Registry-based detection connects CMake configuration to the host Windows SDK installation layout.
- Error messages are surfaced through `cmMakefile::IssueMessage`, so higher-level configure flows stop early when the environment cannot satisfy the requested generator/system combination.

## Risks
- Registry-only detection is fragile if SDK installers change key locations or if a partial installation leaves misleading keys behind.
- `host=ARM64` acceptance in this generator may outpace what the actual VS12 toolchain reliably supports if the rest of the stack does not validate it elsewhere.
- The code hardcodes support to Windows Phone/Store 8.1 plus inherited VS11 cases, so unexpected `CMAKE_SYSTEM_VERSION` values fail immediately.

## Test/Build Signals
- Configuration signal: requesting unsupported Windows Phone/Store system versions should produce deterministic fatal errors during configure.
- Environment signal: the generator’s success path depends on real registry visibility for `VisualStudio\\12.0`, `WindowsPhone\\v8.1`, and Store library keys.
- Build signal: when configuration succeeds, downstream project files should carry `v120` or `v120_wp81` as the platform toolset, confirming the selection path executed.
