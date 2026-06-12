# Research: sources/cmake/Source/cmQtAutoGenInitializer.h

## Purpose
This header declares the per-target autogen initializer that converts one CMake target into the generator-time representation needed for moc, uic, and rcc. It is the central data model for autogen target creation and metadata emission.

## Important APIs/Data Structures
- `cmQtAutoGenInitializer : public cmQtAutoGen` is the main class.
- Public API:
  - static `GetQtVersion(...)`
  - constructor taking global initializer, generator target, Qt version, enabled-tool flags, and global-target flags
  - `InitCustomTargets()`
  - `SetupCustomTargets()`
- Tool-specific state holders:
  - `Qrc` for one `.qrc` workload, including lock file, info file, settings file, output file, options, uniqueness flag, and resource lists
  - `MUFile` for one moc/uic scanned file, including config filtering, skip flags, and generated status
  - `GenVarsT` as a shared base for tool executable configuration and probed features
  - nested `MocT`, `UicT`, and `RccT` with specialized fields such as compilation files, predefs, macro filters, ui header outputs, and qrc lists
  - `AutogenTarget` and `Dir` structs for filesystem layout and target dependency bookkeeping
- Key helpers declared here:
  - scanning and setup methods (`InitMoc`, `InitUic`, `InitRcc`, `InitScanFiles`, `InitAutogenTarget`, `InitRccTargets`)
  - metadata writers (`SetupWriteAutogenInfo`, `SetupWriteRccInfo`)
  - generated-source registration and filename helpers
  - `GetQtExecutable(...)`, `GetMocBuildPath(...)`, `handleSkipPch(...)`

## Control Flow
- The header shows a clear split between configure/generate-time analysis and execution-time metadata output.
- Construction captures immutable context, while `InitCustomTargets()` builds up internal state and `SetupCustomTargets()` persists that state into files and build rules.
- `MocOrUicEnabled()` is a small but important routing helper because moc/uic share the `_autogen` target while rcc can be separate.

## Dependencies
- Inherits shared config-string templates and version helpers from `cmQtAutoGen`.
- Uses forward declarations for generator and source model classes to limit includes.
- Stores `cmFilePathChecksum` for stable qrc output naming.
- Relies heavily on standard containers for per-config and per-file bookkeeping.

## Integration Points
- `friend class cmQtAutoGenGlobalInitializer;` shows that construction and feature probing are coordinated by the global initializer.
- The declared data members mirror the JSON schema later emitted into `AutogenInfo.json` and autorcc info files.
- `AddGeneratedSource(...)` and source-group helpers signal direct mutation of the original build target's source list.

## Risks
- The class aggregates most autogen state in a single object, so field invariants are broad and easy to break during refactors.
- Per-config `ConfigString` and `ConfigStrings<T>` usage means consumers must handle both default and config-specific values correctly.
- Because header declarations expose many mutable structs, implementation changes can accidentally create tight coupling across methods.

## Test/Build Signals
- The presence of separate init/setup methods suggests tests should distinguish graph construction from metadata emission.
- `Qrc`, `MUFile`, and the tool state structs show the main observable outputs: generated file paths, dependency sets, options, and per-config expansions.
