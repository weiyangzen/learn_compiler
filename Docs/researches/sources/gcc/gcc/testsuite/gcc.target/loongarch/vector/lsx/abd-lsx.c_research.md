# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/abd-lsx.c

## Purpose
This LSX test verifies recognition of absolute-difference idioms for signed and unsigned element types. It covers both direct ternary-based absolute difference and max/min subtraction forms.

## Important APIs/Data Structures
- Macros `ABD`, `MAX`, `MIN`, `FUNC1`, and `FUNC2`.
- Generated functions `sabd1_*`/`uabd1_*` test expand-time patterning, while `sabd2_*`/`uabd2_*` test combine-time optimization.
- Element types span `char`, `short`, `int`, and `long`.

## Control Flow
- Each generated function loops over `N` elements and computes an absolute difference into `out[i]`.
- `FUNC1` uses an explicit conditional absolute value form.
- `FUNC2` rewrites the same logic as `MAX - MIN`, expecting the combiner to recover `vabsd.*`.

## Dependencies
- `-O3 -mlsx -fdump-rtl-expand-all`.
- No external headers.

## Integration Points
- Tests both middle-end and backend stages: RTL expand dumps for named patterns and final assembler for vector absolute-difference instructions.
- LSX counterpart to similar LASX absolute-difference idiom coverage.

## Risks
- Dump-pattern checks are implementation-detail sensitive.
- The test exercises fixed-size loops only and does not inspect runtime values.

## Test/Build Signals
- `scan-rtl-dump` checks for `ABD` during expand.
- `scan-assembler-times` checks for `vabsd.b/bu/h/hu/w/wu/d/du` in the `sabd2_*`/`uabd2_*` functions.
- Compile-only.
