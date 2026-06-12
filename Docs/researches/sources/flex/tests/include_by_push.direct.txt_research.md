# Research: sources/flex/tests/include_by_push.direct.txt

## Purpose
This is the root input for the push-buffer-state include test. It verifies that the initial file can resume after nested buffers are popped.

## Important APIs / Data Structures
No code APIs are present. The important structure is one include directive wrapped by root file prologue/epilogue lines.

## Control Flow
The scanner echoes the opening line, pushes a nested buffer for `_2.txt`, later returns, and echoes the closing line.

## Dependencies
It depends on `include_by_push.direct.l` and the nested `_2`/`_3` fixtures.

## Integration Points
This file exercises the top-level suspend/resume behavior of the built-in buffer stack.

## Risks
It is a single happy-path include chain with no syntax variation.

## Test / Build Signals
Success is visible in correctly ordered echoed output across root and nested files.
