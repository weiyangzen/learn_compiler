# Research: sources/flex/tests/include_by_reentrant.direct.txt

## Purpose
This is the root fixture for the recursive reentrant-scanner include test. It demonstrates that the parent scanner can resume after a child scanner finishes an included file.

## Important APIs / Data Structures
No APIs are present. The important structure is one include directive surrounded by recognizable root text, with periods included in the text lines to distinguish this fixture family.

## Control Flow
The root scanner echoes the opening line, spawns a nested scanner for `_2.txt`, then resumes and echoes the final root line.

## Dependencies
It depends on `include_by_reentrant.direct.l` and the nested `_2` and `_3` fixtures.

## Integration Points
This file anchors the recursive scanner-creation path and makes it easy to compare output ordering against the buffer-switching variants.

## Risks
Only the happy-path nesting case is covered; there are no missing files or include loops.

## Test / Build Signals
Success is correct output order across recursively spawned scanners and return to the root file.
