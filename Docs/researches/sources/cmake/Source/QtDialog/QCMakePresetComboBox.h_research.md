# Research: sources/cmake/Source/QtDialog/QCMakePresetComboBox.h

## Purpose
Declares the preset-selection combo box wrapper used by the main GUI.

## Important APIs/Data Structures
- Inherits `QComboBox`.
- Exposes `presets()`, `presetName()`, `setPresets(...)`, and `setPresetName(...)`.
- Emits `presetChanged(QString const&)`.
- Stores the backing `QCMakePresetItemModel`, reset state, and last-emitted preset name.

## Control Flow
The header defines a controlled signal-emission API over a regular combo box so callers can work in terms of preset names rather than row numbers.

## Dependencies
- Includes Qt combo-box types and `QCMakePreset.h`.

## Integration Points
Used directly in `CMakeSetupDialog` and backed by `QCMakePresetItemModel`.

## Risks
Because stateful signal suppression lives inside the widget, misuse through direct base-class APIs could bypass the intended preset-name semantics.

## Test/Build Signals
The header is MOC-processed and built as part of the GUI library. Signal/slot compilation and widget/model integration are the main immediate checks.
