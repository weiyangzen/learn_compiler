# Research: sources/flex/tests/include_by_buffer.direct.txt

## Purpose
This is the root fixture for the manual-buffer include-recursion test. It contains normal text before and after an include directive so the scanner must suspend and later resume the parent buffer.

## Important APIs / Data Structures
There are no code APIs. The important structure is the embedded directive `#include <include_by_buffer.direct_2.txt>` between two sentinel text lines.

## Control Flow
A compatible scanner echoes the first line, recognizes the include directive, scans the nested file, then returns and echoes the final line from the original buffer.

## Dependencies
It depends on `include_by_buffer.direct.l` and on the presence of the nested `_2` and `_3` files.

## Integration Points
This file anchors the include chain and demonstrates whether buffer switching preserves the parent file position across nested scans.

## Risks
Coverage is limited to one simple include path with valid syntax. It does not test cycles, missing files, or depth overflow.

## Test / Build Signals
Success is correct output ordering across all nested files and final return to the root file after included content completes.
