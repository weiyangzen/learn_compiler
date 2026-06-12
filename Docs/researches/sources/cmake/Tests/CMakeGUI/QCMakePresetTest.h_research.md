# Research: sources/cmake/Tests/CMakeGUI/QCMakePresetTest.h

## Purpose
Declares the Qt fixture for `QCMakePreset` comparison-operator tests.

## Important APIs/Data Structures
- `class QCMakePresetTest : public QObject`.
- Private slots `equality()` and `equality_data()`.
- `Q_OBJECT`.

## Control Flow
- No executable logic in the header; QtTest uses the declared slots to run the data-driven comparison checks from the implementation.

## Dependencies
- Includes `QCMakePreset.h` so the test target is compiled against the production preset type.
- Includes `<QObject>`.

## Integration Points
- Ties GUI preset model/combo-box behavior to an explicit comparator contract through the paired `.cxx` file.

## Risks
- Narrow declaration-only file; main failure modes are slot-discovery issues and upstream API churn in the preset type.

## Test/Build Signals
- `_data` companion slot indicates table-backed comparator coverage.
