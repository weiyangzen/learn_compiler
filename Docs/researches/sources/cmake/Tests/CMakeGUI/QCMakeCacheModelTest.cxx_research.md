# Research: sources/cmake/Tests/CMakeGUI/QCMakeCacheModelTest.cxx

## Purpose
QtTest implementation for `QCMakeCacheModel`, focused on how `setProperties()` marks newly introduced cache entries and exposes row/column display state after replacing an old property list with a new one.

## Important APIs/Data Structures
- `QCMakeCacheModel` with `setViewType()`, `setProperties()`, `rowCount()`, `index()`, and `data()`.
- `QCMakeProperty` and `QCMakePropertyList`.
- Qt roles `Qt::DisplayRole` and `Qt::BackgroundRole`.
- `QTest` table-driven APIs: `QFETCH`, `QTest::addColumn`, `QTest::newRow`.

## Control Flow
- Defines a local `makeProperty()` helper to build compact `QCMakeProperty` fixtures.
- `setNewProperties_data()` registers old/new property vectors plus expected names, values, and background brushes.
- `setNewProperties()` creates a flat cache model, loads the old list, replaces it with the new list, then iterates all rows to compare displayed names, values, and background highlighting against the fetched expectations.
- `QTEST_MAIN` turns the file into a standalone Qt test executable.

## Dependencies
- Includes `QCMakeCacheView.h` for the model/property declarations.
- Uses QtCore/QtGui types such as `QString`, `QVector`, `QVariant`, `QBrush`, `QColor`.
- Uses `QtTest` for assertions and data-driven execution.

## Integration Points
- Validates GUI behavior expected by the CMake GUI cache editor when cache entries are reloaded.
- The red `QBrush{QColor{255, 100, 100}}` expectation documents the visual contract for newly added properties.

## Risks
- Assumes flat view ordering and new-entry coloring semantics remain stable; UI refactors can break the test without changing user-visible functionality elsewhere.
- The test checks both columns for identical background role behavior, so column-specific styling changes would fail it.

## Test/Build Signals
- Built as a Qt test binary and run via `QTEST_MAIN`.
- Covers empty input, full replacement, mixed new/old entries, and overridden values where highlighting should disappear.
