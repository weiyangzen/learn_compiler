# Research: sources/cmake/Tests/CMakeGUI/QCMakePresetItemModelTest.cxx

## Purpose
Validates how `QCMakePresetItemModel` transforms preset objects into row data for multiple Qt item roles, including the synthetic separator/custom rows.

## Important APIs/Data Structures
- `QCMakePresetItemModel` with `setPresets()`, `rowCount()`, `index()`, and `data()`.
- `QCMakePreset` values stored into `Qt::UserRole`.
- `QItemDataHash = QHash<Qt::ItemDataRole, QVariant>` for expected per-row role maps.
- `QSignalSpy` on `modelAboutToBeReset` and `modelReset`.

## Control Flow
- `initTestCase()` registers `QCMakePreset` comparators for Qt 5.
- `initTestCase_data()` builds shared fixture rows describing preset lists and expected data maps for each model row, including disabled presets, a separator row, and a `<custom>` row with italic font.
- `data_data()` iterates through the tested roles.
- `data()` fetches global preset/data fixtures and a role, resets the model with `setPresets()`, checks reset signals, then compares actual per-row role values with expectations.

## Dependencies
- Includes `QCMakePreset.h`, `QCMakePresetItemModel.h`, and multiple Qt containers/value classes.
- Relies on `QtTest` global data fetching semantics.

## Integration Points
- Encodes the presentation rules for the presets list view used by CMake GUI.
- Verifies accessibility, tooltip, display, font, and user-data behavior in one place, which is relevant to both UI rendering and selection logic.

## Risks
- Hard-codes the existence and order of synthetic rows, so UX changes in the model may need synchronized test updates.
- Depends on `QVariant::fromValue(QCMakePreset)` comparator support; Qt version transitions can affect this.

## Test/Build Signals
- Uses both per-test and global test data tables.
- Explicit reset-signal checks ensure model-notification semantics are treated as part of the public contract.
