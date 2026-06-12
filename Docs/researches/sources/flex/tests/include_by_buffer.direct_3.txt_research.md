# Research: sources/flex/tests/include_by_buffer.direct_3.txt

## Purpose
This is the leaf fixture in the manual-buffer include recursion chain. It marks the deepest included file and confirms that unwinding can begin after a simple terminal payload.

## Important APIs / Data Structures
There are no APIs. The file has just a beginning line and an ending line, with no further include directive.

## Control Flow
The scanner reads both lines and reaches EOF, which should trigger buffer deletion and restoration of the caller buffer.

## Dependencies
It depends on the include-capable scanner that entered it from `_2.txt`.

## Integration Points
The file is the point where EOF unwinding is first exercised in the nested-include stack.

## Risks
The leaf has no malformed syntax or further recursion, so it only validates the simplest unwind path.

## Test / Build Signals
Successful handling means the scanner returns cleanly to `_2.txt` after consuming this file.
