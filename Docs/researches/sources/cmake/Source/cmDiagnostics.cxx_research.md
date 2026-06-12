# Research: sources/cmake/Source/cmDiagnostics.cxx

## Purpose
Implements string/category conversions and compile-time validation for CMake's diagnostic-category tree.

## Important APIs/Data Structures
- `GetActionString`, `GetCategoryString`, `GetDiagnosticAction`, `GetDiagnosticCategory`.
- Internal helper `stringToCategory`.
- `validateDiagnosticsSubtree` static assertion checks category-table ordering against the documented depth-first hierarchy.

## Control Flow
At compile time, the subtree validator ensures the category table ordering matches the parent-child encoding required by the macros in the header. At runtime, helper functions map between enum values and textual names such as `WARN`, `FATAL_ERROR`, and `CMD_DEPRECATED`.

## Dependencies
Depends on `cmDiagnostics.h`, `cmStringAlgorithms.h`, and `cmext/string_view`. Uses a static `std::map` for category lookup.

## Integration Points
This file backs command-line, preset, and scripting interfaces that accept or print diagnostic names/actions. The compile-time check protects the structure expected by any code that traverses categories hierarchically.

## Risks
The macro-driven table and string mappings must stay synchronized. A misleading diagnostic string in `PrintHelpOneDiagnostic` elsewhere would not be caught here, so consumers still need integration coverage.

## Test/Build Signals
The strongest signal is the `static_assert` on category ordering. Runtime tests should cover all known action strings and category lookups, including invalid inputs.
