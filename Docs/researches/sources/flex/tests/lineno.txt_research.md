# Research: sources/flex/tests/lineno.txt

## Purpose
This fixture is crafted to test line-number accounting across normal words, blank lines, whitespace-only spans, numeric lines, and deliberate manual adjustments to `yylineno`. It is effectively a scenario script for line-tracking behavior.

## Important APIs / Data Structures
There are no file-local APIs. The key structures are multiple newline-separated text blocks, explicit blank lines, and final lines mentioning `yylineno++` and `yylineno--`.

## Control Flow
A line-aware scanner can process ordinary text first, then numeric-only lines, then runs of blank lines, and finally special sentinel lines that trigger manual line counter modification in scanner actions.

## Dependencies
Its meaning depends on a line-number-focused scanner not included in this subset.

## Integration Points
The file integrates with tests of `%option yylineno`, explicit `testget_lineno()` accessors, and any custom scanner actions that mutate line counters mid-stream.

## Risks
Because the interesting behavior is in the companion scanner, the fixture alone cannot guarantee what should happen after manual counter edits. It is strong on newline variety but not on syntax diversity.

## Test / Build Signals
A passing run should show consistent reported line numbers through ordinary sections and controlled, reversible effects around the sentinel `yylineno++` / `yylineno--` section.
