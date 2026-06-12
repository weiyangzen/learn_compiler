# Research: sources/cmake/Tests/CMakeGUI/QCMakePresetComboBoxTest.h

## Purpose
Declares the Qt fixture for combo-box preset selection signal tests.

## Important APIs/Data Structures
- `class QCMakePresetComboBoxTest : public QObject`.
- Single private slot: `changePresets()`.
- `Q_OBJECT` macro for Qt test introspection.

## Control Flow
- No runtime logic in the header; it exposes one test slot that QtTest invokes from the implementation file.

## Dependencies
- Includes `QCMakePresetComboBox.h` to bind the test to the production widget API.
- Includes `<QObject>`.

## Integration Points
- Couples the test target directly to the combo-box widget implementation used by CMake GUI preset selection.

## Risks
- Very small surface area; breakage mainly comes from test-discovery issues or widget header API changes.

## Test/Build Signals
- The single-slot layout indicates this header supports one end-to-end signal-contract test in the paired `.cxx` file.
