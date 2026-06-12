# Research: sources/cmake/Source/QtDialog/QCMake.cxx

## Purpose
Implements the Qt-facing wrapper around the core `cmake` library, translating backend operations and cache state into signals, slots, and Qt data types suitable for the GUI thread model.

## Important APIs/Data Structures
- Owns `std::unique_ptr<cmake> CMakeInstance`.
- Tracks source/binary directories, generator/platform/toolset, environment, preset graph, available generators, and interrupt state.
- Main operations are `setSourceDirectory`, `setBinaryDirectory`, `setPreset`, `configure`, `generate`, `open`, `setProperties`, `properties`, `loadPresets`, `deleteCache`, `reloadCache`, and diagnostic/debug helpers.
- Helper templates `cache_to_property` and `add_to_property_list` merge preset-provided cache values into GUI-visible properties.

## Control Flow
Construction registers Qt metatypes, installs `cmSystemTools` callbacks, builds the `cmake` instance, and snapshots registered generators. Directory setters normalize paths and then reload cache or presets as needed. `configure()` and `generate()` temporarily replace the process environment, set backend state, clear interrupts, and invoke the core CMake operations before emitting completion signals. `properties()` walks backend cache entries and overlays preset-provided cache variables and toolchain-file values so the GUI sees effective initial state.

## Dependencies
- Depends on core CMake classes such as `cmake`, `cmState`, `cmGlobalGenerator`, `cmExternalMakefileProjectGenerator`, `cmCMakePresetsGraph`, and `cmDiagnostics`.
- Uses Qt meta-object types, `QProcessEnvironment`, and `QAtomicInt`.

## Integration Points
This is the backend object owned by `QCMakeThread` and connected extensively by `CMakeSetupDialog`. It is the only major bridge between GUI widgets and the real CMake engine.

## Risks
The class mutates process-global `cmSystemTools` callbacks and environment variables, which is workable in the GUI’s thread model but sensitive to lifecycle mistakes. Preset overlay behavior can diverge from the saved cache if callers do not understand that displayed properties may be synthesized rather than already persisted.

## Test/Build Signals
Built into `CMakeGUILib`. High-value signals are cache load/save correctness, interrupt behavior, environment replacement, preset loading/overlay, generator discovery, and open-project dry-run behavior.
