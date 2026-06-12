# Research: sources/cmake/Tests/CMakeGUI/QCMakePresetTest.cxx

## Purpose
Tests comparison semantics for `QCMakePreset`, covering equality and ordering across every struct field.

## Important APIs/Data Structures
- `QCMakePreset`.
- Local helpers `makePreset()` and templated field-overriding `makePreset(T QCMakePreset::*field, U&& value)`.
- QtTest columns for `rhs`, `equal`, `lt`, and `gt`.

## Control Flow
- Builds a canonical preset fixture.
- `equality_data()` constructs rows where exactly one field changes at a time.
- `equality()` compares `lhs` to the fetched `rhs` using all relational operators and asserts consistency (`!=`, `>=`, `<=` derived from `==`, `<`, `>` expectations).

## Dependencies
- Includes `QCMakePreset.h` and `QtTest`.
- Uses `std::forward` for the field mutation helper.

## Integration Points
- Documents the ordering contract used wherever presets are sorted or compared in GUI code.
- Any change to `QCMakePreset` comparison operators should be reflected here to keep ordering stable across widgets and models.

## Risks
- Ordering tests assume lexicographic comparison by the current field sequence; adding fields or reordering comparisons will break the assertions.
- Because the test checks all relational operators, inconsistent operator overload implementations fail loudly.

## Test/Build Signals
- Table-driven QtTest case with one row per field mutation plus a control row.
- `QTEST_MAIN` exposes the file as a standalone unit test.
