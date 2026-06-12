# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-18.c

## Purpose
This file tests the same hard-float versus soft-float precedence logic as `tattr-m31-17.c`, but from the opposite baseline: `-msoft-float`. It confirms that functions can selectively opt into hard-float, opt back out, and combine pragma and attribute settings without leaking changes across reset boundaries.

## Important APIs/Data Structures
- `__attribute__((target ("soft-float")))` and `("hard-float")` are the per-function controls.
- `#pragma GCC target` and `#pragma GCC reset_options` are the scoped control mechanism.
- `dg-options` defines a z10/z13 31-bit baseline with `-msoft-float`, `-mbackchain`, `-mno-hard-dfp`, `-mno-htm`, `-mno-vx`, and `-msmall-exec`.
- `hf0` and `hf1` are the key assembly markers used in assertions.

## Control Flow
- `fn_default_start` captures the baseline option set with `hf0`.
- Attribute-only cases switch between soft and hard float and then repeat the key in opposite orders to test rightmost precedence.
- Pragma-only sections mirror those cases lexically, separated by `reset_options`.
- Mixed tests show that a function-level attribute remains the final source of truth even when a surrounding pragma picks the opposite float mode.
- `fn_default_end` verifies that after all resets the file returns to the original soft-float baseline.

## Dependencies
- DejaGnu assemble/test directives and assembly scanning.
- GCC `s390` backend support for float-mode target strings and debug marker comments.
- No runtime dependencies or included headers.

## Integration Points
- Complements the hard-float baseline test by checking for asymmetric bugs in option merging.
- Confirms that toggling float mode leaves unrelated markers (`ar4`, `tu7`, `bc1`, `hd0`, `ba1`, `ht0`, `se1`, `mv1`) untouched.
- Acts as one cell in the testsuite-wide matrix of single-option precedence cases.

## Risks
- The test observes compiler state rather than generated code, so it may miss downstream codegen issues.
- Marker formatting changes under `-mdebug` can cause false regressions.
- It does not test ABI compatibility or runtime library fallback paths associated with soft-float mode.

## Test/Build Signals
- Baseline functions should emit `hf0` alongside `ar4`, `tu7`, `ba1`, and `ht0`.
- `hard-float` cases must change only the float marker to `hf1`.
- Precedence checks expect `hard-float,soft-float` to resolve to `hf0`, while `soft-float,hard-float` resolves to `hf1`.
- The file is assemble-only under `dg-do assemble { target { ! lp64 } }` with `-save-temps -mdebug`.
