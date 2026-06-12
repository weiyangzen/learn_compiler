# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse4_1-round-data.h

## Purpose
This header centralizes the data model shared by the SSE4.1 rounding tests. It defines the vector/scalar union views and the record layouts used by the round/ceil/floor test files to pair vector inputs with expected scalar answers.

## Important APIs/Data Structures
The important data structures are `union value`, `struct data`, and `struct data2`. They provide both vector and scalar views of the same payload so the rounding tests can feed vector intrinsics while comparing individual lanes against `double` answer arrays; the sentinel macros `PASSTHROUGH` and `IGNORED` document untouched-lane expectations.

## Control Flow
There is no executable control flow in this header. Instead, it defines the storage layout that downstream rounding tests instantiate, then those tests and driver headers iterate over the resulting `data` tables.

## Dependencies
This file has no direct include list of its own and relies on being included from a surrounding translation unit.

## Integration Points
This header integrates with the rounding suite by being included after the including file defines `VEC_T`, `FP_T`, and usually `ROUND_INTRIN`. That pattern lets one shared data schema drive several distinct SSE4.1 round/ceil/floor tests without hard-coding a single vector type.

## Risks
Conversion and rounding checks are sensitive to boundary values, tie handling, and the difference between current-direction and explicit rounding modes.

## Test/Build Signals
This header carries no standalone `dg-*` directives. Its build/run signals come indirectly from the sibling `.c` files that include it into DejaGnu-managed translation units.
