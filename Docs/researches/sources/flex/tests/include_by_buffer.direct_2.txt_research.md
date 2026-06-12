# Research: sources/flex/tests/include_by_buffer.direct_2.txt

## Purpose
This is the middle layer of the manual-buffer include chain. It verifies that inclusion can recurse beyond one level while still restoring the caller buffer correctly.

## Important APIs / Data Structures
No APIs are present. Structurally it mirrors the root file: a beginning line, one include directive to `_3`, and an ending line.

## Control Flow
The scanner enters this file from the root include, echoes the first line, descends again into `_3`, then resumes and echoes the closing line before returning to the parent buffer.

## Dependencies
It depends on `include_by_buffer.direct.l` and on `include_by_buffer.direct_3.txt`.

## Integration Points
This file is the recursion step that proves the include mechanism is stack-based rather than single-level.

## Risks
It tests only the happy path and a depth of exactly two nested includes.

## Test / Build Signals
Correct output ordering through `_3` and back is the expected runtime signal.
