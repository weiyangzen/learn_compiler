# Research: sources/flex/tests/include_by_push.direct_2.txt

## Purpose
This is the middle file in the push-buffer include chain, used to prove nested push/pop behavior beyond one level.

## Important APIs / Data Structures
There are no APIs. The structure is a beginning line, an include to `_3`, and an ending line.

## Control Flow
The scanner enters from the root buffer, pushes again into `_3`, then resumes this file and finally pops back to the root.

## Dependencies
It depends on `include_by_push.direct.l` and `include_by_push.direct_3.txt`.

## Integration Points
This file is the recursive step that distinguishes a true buffer stack from a single replacement buffer.

## Risks
Only the clean recursive path is covered.

## Test / Build Signals
Success is correct nested output and seamless return to the caller file.
