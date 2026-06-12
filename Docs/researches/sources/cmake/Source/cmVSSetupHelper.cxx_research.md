# Research: sources/cmake/Source/cmVSSetupHelper.cxx

## Purpose
Implements discovery and selection of Visual Studio installations, toolsets, and Windows SDK presence using COM, `vswhere`, and selected environment fallbacks.

## Important APIs/Data Structures
Implements `cmVSSetupAPIHelper` methods such as `Initialize`, `EnumerateVSInstancesWithCOM`, `EnumerateVSInstancesWithVswhere`, `EnumerateAndChooseVSInstance`, `ChooseVSInstance`, `LoadSpecifiedVSInstanceFromDisk`, and getters for install path, version, toolset, and SDK availability. `VSInstanceInfo` stores the chosen installation metadata.

## Control Flow
Construction initializes COM and optionally the Setup Configuration COM interfaces. `EnumerateAndChooseVSInstance()` is the main orchestrator: it first honors an already chosen instance, then handles EWDK mode from environment variables, then enumerates all candidates via COM or `vswhere`, filters by requested major version and optional explicit location/version, prefers environment hints, and otherwise picks the best instance with `ChooseVSInstance()`. Per-instance enrichment reads the VC tools default-version file and inspects registered packages for Win10/Win11 and Win8.1 SDK components.

## Dependencies
Depends on Windows COM and Setup Configuration interfaces, `cmsys::Encoding` for BSTR conversion, `cmsys::ifstream` for toolset file probing, `cmSystemTools` for filesystem, environment, path comparison, and process execution, and JSON parsing for `vswhere` output when not bootstrapping.

## Integration Points
This file is CMake's Visual Studio discovery backend, used by generators or detection logic that need a suitable VS instance and toolchain metadata. It integrates environment-driven enterprise WDK setups with normal installer-based discovery.

## Risks
The code has several fallback layers with different fidelity: COM can inspect installed components, `vswhere` assumes Win10 SDK availability and cannot recover Win8.1 SDK state, and direct-on-disk loading trusts the caller's version hint. COM pointer management is handwritten, so lifetime or reference-count mistakes would be high impact.

## Test/Build Signals
Builds are Windows-specific and split by `CMAKE_BOOTSTRAP` because JSON-based `vswhere` parsing is excluded there. Good runtime signals include matching environment hints, correctly preferring instances with newer SDK support, and successful extraction of `Microsoft.VCToolsVersion.default.txt`.
