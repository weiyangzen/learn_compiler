# Research: sources/cmake/Tests/CMakeGUI/QCMakePresetComboBoxTest.cxx

## Purpose
Exercises `QCMakePresetComboBox` signal behavior when presets are installed, selected, replaced, and cleared.

## Important APIs/Data Structures
- `QCMakePresetComboBox` with `setPresets()` and `setPresetName()`.
- `QCMakePresetComboBox::presetChanged` observed through `QSignalSpy`.
- Inline `QCMakePreset` fixture values embedded in `setPresets()` calls.

## Control Flow
- Creates a combo box and a `QSignalSpy`.
- Verifies no signal emission for empty preset lists, empty selections, or unknown preset names.
- Installs a single preset, selects it, replaces the preset definition while keeping the name, then tests fallback to empty when the current preset disappears.
- Temporarily blocks signals to verify UI-internal state changes do not leak unexpected emissions.
- Clears all presets and confirms the widget emits a reset-to-empty event.

## Dependencies
- Depends on `QCMakePresetComboBox` and QtTest infrastructure.
- Uses `QSignalSpy`, `QVariant`, and `QString` to compare emitted arguments.

## Integration Points
- Guards the contract between the presets UI and any downstream code listening for `presetChanged`.
- Encodes the rule that matching by preset name is what preserves selection across preset object updates.

## Risks
- The test is sensitive to exact signal counts and ordering; harmless widget implementation changes can require fixture updates.
- Duplicate field comments in the inline preset literals suggest the struct layout is positional and easy to misuse if it evolves.

## Test/Build Signals
- Uses `QTEST_MAIN` and one procedural test slot, `changePresets()`.
- Strong signal-count assertions provide regression coverage for spurious or missing `presetChanged` emissions.
