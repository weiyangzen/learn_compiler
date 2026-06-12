# Research: sources/flex/tests/include_by_push.direct_3.txt

## Purpose
This leaf file closes the push-buffer include chain and forces EOF-driven pop behavior at the deepest nesting level.

## Important APIs / Data Structures
There are no APIs. The file has two plain text lines and no further include directives.

## Control Flow
The scanner reads the file to EOF, then the include mechanism pops back to `_2.txt`.

## Dependencies
It depends on the include-capable scanner that opened it from `_2.txt`.

## Integration Points
It serves as the deepest nested buffer whose completion triggers the first unwind.

## Risks
The leaf is intentionally simple and does not stress syntax validation.

## Test / Build Signals
Expected success is clean return to the parent buffer after EOF.
