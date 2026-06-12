# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-helpers++.h

## Purpose
Provides a single inline utility for C++ libgdiagnostics tests to create a range spanning a start and end column on the same file and line.

## Important APIs/Data Structures
Defines `libgdiagnostics::make_range(manager&, file, line_num_t, column_num_t, column_num_t)`. It constructs two `physical_location` values with `new_location_from_file_line_column` and combines them with `new_location_from_range`.

## Control Flow
The function is purely combinational: build start location, build end location, return a merged range whose caret point is the start location.

## Dependencies
Depends on the C++ wrapper types `manager`, `file`, `physical_location`, `line_num_t`, and `column_num_t` from `libgdiagnostics++.h`.

## Integration Points
Included by wrapper-based tests such as `test-fix-it-hint.cc` and `test-labelled-ranges.cc`. It mirrors the helper of the same name in `test-helpers.h`, keeping C and C++ test code structurally aligned.

## Risks
The helper assumes single-line ranges and uses the start location as both caret and beginning of the range. Tests needing multi-line or different caret semantics cannot reuse it unchanged.

## Test/Build Signals
This header has no standalone tests, but successful compilation and correct downstream caret highlighting in wrapper tests indirectly validate it. Failures would typically surface as wrong underlines or build errors in dependent tests.
