# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/mask_struct_load_run-5.c

## Purpose
This file is the runtime checker for the masked segmented-load variant that combines 6 interleaved source fields into one destination element under a per-element condition.

## Important APIs/Data Structures
It includes the matching compile file and then `#undef`s and redefines `TEST_LOOP` as a test harness. The harness allocates stack arrays for `out`, `in`, and `mask`, invokes the generated `NAME##_6` function family, and uses `N = 100` cases per type combination.

## Control Flow
The runtime loop initializes a deterministic mask pattern (`i % 5 <= i % 3`), fills the interleaved input buffer, calls the generated function, and recomputes `if_true` versus `if_false` for every element before aborting on mismatch.

## Dependencies
Its local dependency is the included `mask_struct_load-5.c` source, which supplies the `TEST` macro expansion and the generated typed functions. It also relies on the `riscv_v` run target and `-mrvv-vector-bits=scalable`.

## Integration Points
This runtime wrapper closes the loop on the compile-only segmented-load regression: the compile file proves opcode selection, while this file proves the source semantics across the same matrix of output, input, and mask types.

## Risks
The stack-allocation model is broad but finite because `N` is only 100. The biggest semantic risk is type-promotion behavior in the per-lane sum, especially for narrow integers and `_Float16` builds inherited from the included source.

## Test/Build Signals
The main signals are `dg-do run { target { riscv_v`, `-mrvv-vector-bits=scalable -fno-vect-cost-model`. Success is purely runtime and is reported only by reaching `return 0`.
