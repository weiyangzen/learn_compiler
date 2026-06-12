# Research: sources/cmake/Source/QtDialog/QCMakePreset.h

## Purpose
Declares the GUI-facing value object that represents one configure preset.

## Important APIs/Data Structures
- `QCMakePreset` stores `name`, `displayName`, `description`, `generator`, `architecture`, `setArchitecture`, `toolset`, `setToolset`, and `enabled`.
- Declares all six comparison operators.
- Registers the type with Qt via `Q_DECLARE_METATYPE(QCMakePreset)`.

## Control Flow
This is a passive data carrier. Behavior is supplied by the comparison operators in the corresponding `.cxx` file and by callers that populate it from `cmCMakePresetsGraph`.

## Dependencies
- Includes Qt string/variant support and `cmCMakePresetsGraph.h`.

## Integration Points
Used by `QCMake`, `QCMakePresetItemModel`, `QCMakePresetComboBox`, and `CMakeSetupDialog`.

## Risks
The struct duplicates a subset of preset graph state, so it can drift if preset semantics evolve and this wrapper is not updated.

## Test/Build Signals
Metatype registration and model/view use in the GUI are the main build signals. Preset round-trip and equality behavior are the key functional checks.
