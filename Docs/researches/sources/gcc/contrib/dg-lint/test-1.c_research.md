# Research: sources/gcc/contrib/dg-lint/test-1.c

## Purpose
`test-1.c` is a compact negative fixture for `dg-lint`. It collects malformed, misspelled, and unknown directive spellings intended to trigger linter diagnostics and suggested fixes.

## Important APIs/Data Structures
The file contains only C comments, but the important payload is the variety of embedded `dg-*` directive-like strings: underscore-versus-dash misspellings, missing braces, missing whitespace, trailing punctuation, unknown directives, and a close-spelling typo (`dg-oupyt-file`).

## Control Flow
There is no executable control flow. The file is consumed linearly by `dg-lint`, whose regexes should either recognize valid directives, flag malformed directive attempts, or propose nearest known matches.

## Dependencies
Its only meaningful dependency in this subset is `sources/gcc/contrib/dg-lint/dg-lint`, which interprets these comments as lint targets. It is not intended to compile or link as a normal C test.

## Integration Points
This fixture supports manual or ad hoc validation of `dg-lint` behavior, especially spelling suggestions and malformed-directive detection. Comments reference real-world examples from the GCC testsuite, anchoring the fixture to observed bugs.

## Risks
Because it is comment-only and lacks an automated assertion harness, regressions are detectable only by manually inspecting linter output. If `dg-lint`'s regex rules evolve, this file may silently stop exercising the intended cases.

## Test/Build Signals
The file itself is the signal: it enumerates expected anti-patterns for the linter to catch. There are no compiler build signals, and compilation success would be irrelevant to its role.
