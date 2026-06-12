# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/repeat-7.c

## Purpose
This is the 64-bit signed-integer member of the repeat-pattern family. It builds alternating `int64_t` vectors for widths `v16di`, `v32di`, `v64di`, `v128di`, and `v256di`, but unlike the narrower integer cases it validates a `vmerge.vxm`-based lowering.

## Important APIs/Data Structures
- `DEF_REPEAT(...)` appears 5 times, once per fixed-length 64-bit vector width covered by the file.
- The `di` vector aliases denote signed 64-bit elements.
- The single `scan-assembler-times` directive demands a specific instruction family: `vmerge.vxm`.

## Control Flow
No explicit runtime control flow is written by hand. The macros likely expand to vector-construction routines, and the DejaGnu layer compiles them and verifies that the chosen lowering path uses merge instructions.

## Dependencies
The file depends on uninspected definitions in `def.h` and on the same RVV compilation mode used by neighboring repeat tests: RV64GCV, ZVFH, `-O3`, and LMUL up to `m8`.

## Integration Points
The key integration point is backend instruction selection for fixed-length 64-bit vector synthesis. This file is especially useful for tracking when wider-lane repeat patterns stop using the `vmv.v.x` strategy seen in narrower tests.

## Risks
The file is more specialized than the other repeat tests because it asserts a different instruction family. If backend heuristics legitimately change between merge-based and move-based materialization, this test will fail even if the generated code remains correct.

## Test/Build Signals
Success requires exactly 5 `vmerge.vxm` instructions, matching the number of macro instantiations. There is no runtime oracle and no negative scan beyond that count.
