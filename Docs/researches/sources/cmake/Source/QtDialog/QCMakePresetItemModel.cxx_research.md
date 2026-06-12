# Research: sources/cmake/Source/QtDialog/QCMakePresetItemModel.cxx

## Purpose
Implements the item model behind the preset combo box, including disabled presets, a separator row, and a `<custom>` entry.

## Important APIs/Data Structures
- Stores `QVector<QCMakePreset> m_presets`.
- Reserves two synthetic row IDs: `SEPARATOR_INDEX` and `CUSTOM_INDEX`.
- Implements `data`, `flags`, `rowCount`, `columnCount`, `index`, `parent`, `setPresets`, and `presetNameToRow`.

## Control Flow
If there are no presets, the model exposes only the `<custom>` entry. Otherwise it exposes preset rows, then a separator, then `<custom>`. `data()` customizes display text, tooltips, font, and `AccessibleDescriptionRole` so Qt renders the separator correctly. `flags()` disables hidden/unavailable presets by withholding enabled/selectable state unless the preset is marked `enabled`.

## Dependencies
- Includes `QCMakePresetItemModel.h`, `QFont`, and `QCMakeSizeType.h`.

## Integration Points
Used exclusively by `QCMakePresetComboBox` to present backend presets in the main dialog.

## Risks
The synthetic-row scheme depends on `internalId()` conventions; mistakes here can break selection mapping subtly. Accessibility/separator behavior is also tied to Qt internal expectations.

## Test/Build Signals
Built into `CMakeGUILib`. Good checks include enabled/disabled presets, separator rendering, custom fallback behavior, and row mapping from preset names.
