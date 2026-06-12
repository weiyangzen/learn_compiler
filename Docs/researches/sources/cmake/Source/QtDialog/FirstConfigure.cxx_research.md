# Research: sources/cmake/Source/QtDialog/FirstConfigure.cxx

## Purpose
Implements the first-configure wizard that collects the initial generator, platform/toolset, compiler, and cross-compilation inputs before the first CMake configure run.

## Important APIs/Data Structures
- `StartCompilerSetup` manages generator selection plus four compiler setup modes.
- `NativeCompilerSetup`, `CrossCompilerSetup`, and `ToolchainCompilerSetup` collect mode-specific values.
- `FirstConfigure` owns the wizard pages, persists settings with `QSettings`, and exposes getters used to seed cache entries and generator settings.
- `CompilerOption` and `FirstConfigurePages` drive mode/page selection.

## Control Flow
`StartCompilerSetup` builds the first page programmatically, records which generators support platform/toolset selection, and toggles optional UI sections when the generator changes. `CrossCompilerSetup` initializes cross-root and search-mode widgets. `FirstConfigure` captures environment overrides from `CMAKE_GENERATOR*`, creates the pages, restores persisted values with `loadFromSettings()`, and provides getters that route through the currently selected mode. The wizard does not itself configure CMake; it prepares data consumed later by `CMakeSetupDialog::setupFirstConfigure()`.

## Dependencies
- Uses Qt wizard/settings/layout widgets, `Compilers.h`, `QCMakeWidgets`, `QCMakeSizeType.h`, and `cmStringAlgorithms.h`.

## Integration Points
Invoked by `CMakeSetupDialog` when no generator is set for a build tree. Returned values become generator/platform/toolset settings and cache entries such as `CMAKE_C_COMPILER`, `CMAKE_SYSTEM_NAME`, and `CMAKE_TOOLCHAIN_FILE`.

## Risks
Generator capability metadata must stay aligned with backend generator registration or the wizard can expose invalid platform/toolset UI. Persistence logic spans several settings groups and environment overrides, making precedence bugs plausible.

## Test/Build Signals
Built into `CMakeGUILib`. Important regression coverage includes generator capability switching, settings round-trip, environment-variable precedence, and cross-compilation mode cache seeding.
