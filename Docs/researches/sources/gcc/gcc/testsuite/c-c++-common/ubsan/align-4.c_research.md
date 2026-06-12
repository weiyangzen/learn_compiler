# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-4.c

## Purpose
- Limit this to known non-strict alignment targets.

## Important APIs/data structures
- `Preprocessor role`: delegates into sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-2.c rather than defining its own standalone runtime entry points.
- `Types/data`: tagged types: S.

## Control flow
- No standalone control flow lives in this file; after preprocessing, `align-2.c` contributes f1, f2, f3, f4, main.

## Dependencies
- `Direct dependencies`: scoped local includes `sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-2.c`, compiler options `dg-options "-fsanitize=null,alignment -Wno-address-of-packed-member"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 8 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.

## Test/build signals
- `Mode`: `dg-do run` with 15 source line(s) in this file.
- `Options`: dg-options "-fsanitize=null,alignment -Wno-address-of-packed-member".
- `Harness signals`: 8 `dg-output` expectation(s).
