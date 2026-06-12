# Research: sources/flex/tests/yyextra.txt

## Purpose
This long text fixture supplies realistic data for the `yyextra` tests. Because the corresponding scanners buffer every input character through `yyextra` and then replay it, a large and structurally varied text is ideal for stressing dynamic growth of the extra-data buffer.

## Important APIs/Data Structures
The file has no APIs, but its role is tied to the `struct Buffer` extra-data object defined in `yyextra_*.l`. The varied prose, punctuation, and length provide a demanding character stream for repeated buffer enlargement.

## Control Flow
There is no internal control flow. The paired scanners read every character, append it into the extra-data buffer, then dump the accumulated copy back to stdout.

## Dependencies
It depends on `yyextra_c99.l` and `yyextra_nr.l`, or sibling variants not in this subset, plus a harness that compares stdout to the original input, likely with `diff` as mentioned in scanner comments.

## Integration Points
This file integrates as stdin or filename-based input to scanners that exercise `%option extra-type`. The content's main job is to force multiple realloc-style growth steps in user-managed storage.

## Risks
The file is large enough that accidental corruption can be hard to detect by inspection. Since output is expected to match input exactly, even newline normalization can break the test.

## Test/Build Signals
The primary signal is end-to-end byte preservation: the scanner should echo the input exactly after storing it through `yyextra`-backed state. Any mismatch indicates scanner/API or user-state management failure.
