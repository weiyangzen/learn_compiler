# Research: sources/cmake/Tests/RunCMake/cmake-E-bin2c/arg_after_double_hyphen-stderr.txt

## Purpose

This file is an expected `stderr` snapshot for the `arg_after_double_hyphen-stderr.txt` `RunCMake` case. Its purpose is to pin the user-visible diagnostics or return status produced by the paired scenario so regressions in wording, success/failure mode, or emitted commands are caught by text comparison.

## Important APIs and Data Structures

The substantive data structure is the captured line-oriented `stderr` payload itself, for example `^bin2c Usage: -E bin2c \[<options>\.\.\.\] \[--\] \[<input-file> \[<output-file>\]\]$`. Comparison is positional and textual rather than semantic, so exact wording, whitespace, and ordering are important parts of the file's API contract with the test harness.

## Control Flow

There is no executable control flow inside the file. Instead, the surrounding `RunCMake` harness produces runtime output from the paired scenario and compares it against this snapshot; a mismatch changes the test outcome. The logical flow therefore lives in the neighboring case script, while this file anchors the expected terminal state.

## Dependencies

Its only direct dependency is the paired scenario that emits the captured text; if that scenario or the harness changes wording, ordering, or status semantics, this file must change in lockstep.

## Integration Points

The file integrates into the CMake `cmake-E-bin2c` `RunCMake` regression suite rather than standing alone. It integrates through golden-file comparison, serving as the reference artifact for the corresponding case execution.

## Risks

Golden text fixtures are intentionally strict, which makes them good at catching regressions but also fragile with respect to harmless wording, formatting, or path changes. This snapshot is especially narrow because its meaningful payload is only `^bin2c Usage: -E bin2c \[<options>\.\.\.\] \[--\] \[<input-file> \[<output-file>\]\]$`, so even a one-line difference flips the result. The directory-level coupling is high: renaming, moving, or changing nearby paired files without updating the harness will usually break the case.

## Test and Build Signals

The signal is the captured text itself, including lines such as `^bin2c Usage: -E bin2c \[<options>\.\.\.\] \[--\] \[<input-file> \[<output-file>\]\]$`; the harness treats an exact match as success for the paired expectation.
