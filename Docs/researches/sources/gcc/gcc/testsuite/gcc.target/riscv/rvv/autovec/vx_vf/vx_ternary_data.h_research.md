# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_ternary_data.h

## Purpose
This header provides the static input and expected-output tables for ternary `vx_vf` runtime tests. It feeds operations such as `macc`, `madd`, `nmsac`, and `nmsub` with enough signed and unsigned edge cases to validate the generated loops across lane-wise multiply-accumulate style expressions.

## Important APIs/Data Structures
- `N` is fixed at `16`, matching the harnesses in this subset.
- `TEST_TERNARY_DATA(T, NAME)` and `TEST_TERNARY_DATA_WRAP(T, NAME)` build the symbol names consumed by the run files.
- Each dataset is shaped as `[][4][N]`: row `0` stores the scalar `rs1` in element `0`, row `1` stores `vs2`, row `2` stores the initial `vd`, and row `3` stores the expected post-update destination.
- The file defines tables for signed and unsigned `8/16/32/64`-bit variants of `macc`, `nmsac`, `madd`, and `nmsub`.

## Control Flow
Like `vx_binary_data.h`, this file contains no executable control flow. The selected run file chooses one dataset symbol, and `vx_ternary_run.h` later iterates over each record to drive the generated ternary function.

## Dependencies
The header assumes the includer has already exposed fixed-width integer typedefs and that all consumers agree on the `[rs1, vs2, vd, expect]` tuple layout. It also depends on the generated ternary kernels using in-place destination updates, since the third row is both input state and the buffer that gets mutated during execution.

## Integration Points
Every listed `vmacc` and `vmadd` source in this work item includes this header and binds `TEST_DATA` to one of its generated symbols. The data tables are therefore the contract boundary between the macro-generated kernel definitions in `vx_ternary.h` and the generic checking loop in `vx_ternary_run.h`.

## Risks
The tuple layout is denser than the binary tables, so swapping the `vs2` and initial `vd` rows would create subtle false failures. The file intentionally includes extreme values to exercise wraparound and sign behavior, which means edits must preserve exact literal intent. As with the binary tables, only the first lane of the scalar row is semantically consumed by the harness.

## Test/Build Signals
The header itself is not a standalone test. Its practical signal comes from the runtime harness: any mismatch between these literals and the generated ternary loop semantics results in `__builtin_abort()` from the including `dg-do run` test.
