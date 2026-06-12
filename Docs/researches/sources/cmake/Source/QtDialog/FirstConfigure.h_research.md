# Research: sources/cmake/Source/QtDialog/FirstConfigure.h

## Purpose
Declares the first-configure wizard and all wizard-page classes used to gather generator and compiler configuration.

## Important APIs/Data Structures
- Defines `FirstConfigurePages` and `CompilerOption`.
- `StartCompilerSetup` exposes generator/platform/toolset setters/getters, mode queries, and a `selectionChanged` signal.
- `NativeCompilerSetup`, `CrossCompilerSetup`, and `ToolchainCompilerSetup` provide typed accessors for compiler and cross-compilation fields.
- `FirstConfigure` exposes persistence helpers and getters consumed by the main dialog.

## Control Flow
The declarations show a page-driven wizard where the next page depends on the selected compiler strategy. `FirstConfigure` aggregates page data and abstracts mode-specific field access for callers.

## Dependencies
- Includes `QWizard`, `QWizardPage`, `cmake.h`, and generated UI headers `ui_Compilers.h` and `ui_CrossCompiler.h`.

## Integration Points
Consumed directly by `CMakeSetupDialog::setupFirstConfigure()` and indirectly by the cache model, because the returned values become inserted cache entries.

## Risks
The API surface is broad for a GUI wizard, so adding new generator or compiler modes requires coordinated updates across declarations, implementation, `.ui` files, and the main dialog integration.

## Test/Build Signals
The header is compiled and MOC-processed. Build-time signal/slot generation and wizard-page construction are the main immediate validation points.
