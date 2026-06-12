# Research: sources/cmake/Source/QtDialog/QCMakePresetItemModel.h

## Purpose
Declares the one-column model that feeds configure presets into the preset combo box.

## Important APIs/Data Structures
- Inherits `QAbstractItemModel`.
- Exposes standard model overrides plus `presets()`, `presetNameToRow(...)`, and slot `setPresets(...)`.
- Defines sentinel internal IDs `SEPARATOR_INDEX` and `CUSTOM_INDEX`.

## Control Flow
The declaration reflects a flat model with synthetic rows rather than a tree. Callers set a full preset vector, and the model derives row behavior from that snapshot.

## Dependencies
- Includes Qt abstract-model types, `QVector`, `QVariant`, and `QCMakePreset.h`.

## Integration Points
Backs `QCMakePresetComboBox` and therefore the preset controls in `CMakeSetupDialog`.

## Risks
Consumers must not assume a one-to-one mapping between row index and preset index because of the synthetic separator/custom rows.

## Test/Build Signals
The header is MOC-processed and compiled into the GUI library. Model/view integration with combo boxes is the main build-time signal.
