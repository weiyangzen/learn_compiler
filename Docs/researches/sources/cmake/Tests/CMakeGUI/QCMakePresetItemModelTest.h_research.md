# Research: sources/cmake/Tests/CMakeGUI/QCMakePresetItemModelTest.h

## Purpose
Declares the Qt item-model fixture for preset-row role verification.

## Important APIs/Data Structures
- `class QCMakePresetItemModelTest : public QObject`.
- Slots: `initTestCase`, `initTestCase_data`, `data`, and `data_data`.
- `Q_OBJECT` for Qt reflection.

## Control Flow
- Defines the conventional QtTest structure of setup-data population followed by a role-driven test body.

## Dependencies
- Includes `QCMakePresetItemModel.h` and `<QObject>`.

## Integration Points
- Acts as the declaration boundary for the model-role regression test compiled from the paired implementation.

## Risks
- If slot signatures change, QtTest data-binding can fail at runtime.

## Test/Build Signals
- Presence of both `initTestCase_data` and `data_data` indicates layered table-driven coverage in the implementation file.
