# Research: sources/cmake/Source/QtDialog/QCMakePresetComboBox.cxx

## Purpose
Implements the combo box wrapper that displays presets and emits stable preset-name changes.

## Important APIs/Data Structures
- Owns a `QCMakePresetItemModel`.
- Tracks `m_resetting` and `m_lastPreset` to suppress redundant signals.
- Public methods are `presets()`, `presetName()`, `setPresets(...)`, and `setPresetName(...)`.
- Emits `presetChanged(QString const&)`.

## Control Flow
The constructor installs the item model and connects to model reset events so preset selection can be restored after resets. `setPresetName()` maps a preset name to a row. `emitPresetChanged()` compares the current selection with `m_lastPreset` and only emits when the effective preset really changed.

## Dependencies
- Includes `QCMakePresetComboBox.h` and `QCMakePresetItemModel.h`.

## Integration Points
Embedded in the main dialog for preset selection and synchronized with backend `QCMake::presetsChanged` and `QCMake::presetChanged` signals.

## Risks
Selection restoration depends on `m_lastPreset` and signal-blocking behavior, so incorrect ordering during resets could emit stale or duplicate changes.

## Test/Build Signals
Built into `CMakeGUILib`. Useful checks include reset preservation, custom preset fallback, and suppression of spurious `presetChanged` emissions.
