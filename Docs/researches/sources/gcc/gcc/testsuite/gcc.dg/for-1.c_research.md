# Research: sources/gcc/gcc/testsuite/gcc.dg/for-1.c

## Purpose
This is a minimal parser-regression file for an unterminated `for` statement at end of input. The whole source is reduced to the failing construct so the front end must issue the exact recovery diagnostic without unrelated noise.

## Important APIs/Data Structures
The file intentionally keeps its surface area tiny; the significant API is the DejaGnu contract embedded in comments rather than reusable program objects.

## Control Flow
There is no meaningful runtime flow: the parser enters a function body, sees an incomplete `for`, reaches end-of-file, and must emit the anchored error at that final token boundary.

## Dependencies
The file depends on the GCC DejaGnu testsuite harness to honor inline `dg-*` directives. Important build flags: `""`.

## Integration Points
The file plugs straight into parser recovery coverage for `gcc.dg`, complementing larger parser tests by isolating one malformed construct and one exact end-of-input failure mode.

## Risks
The biggest maintenance risk is diagnostic drift: wording, column numbers, or recovery timing can change even when the underlying semantic rule stays correct. Because the source is intentionally malformed, even small parser-recovery adjustments can move or rephrase the failure and break the expected anchor.

## Test/Build Signals
`dg-do` requests `compile`. Expected hard diagnostics: 1 `dg-error` checks. Build configuration of interest: `""`.
