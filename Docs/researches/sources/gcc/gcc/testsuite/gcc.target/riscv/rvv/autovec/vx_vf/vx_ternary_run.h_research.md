# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_ternary_run.h

## Purpose
This header supplies the shared `main()` used by ternary `vx_vf` runtime tests. It centralizes execution and comparison logic so each `vmacc` or `vmadd` source only needs to define the operation-specific macros and then include the harness.

## Important APIs/Data Structures
- Requires `T`, `NAME`, `TEST_DATA`, `TEST_RUN`, and `N` from the including source.
- Interprets `TEST_DATA` as `[][4][N]` records: scalar `rs1`, source vector `vs2`, initial destination `vd`, and expected destination.
- Calls `TEST_RUN(T, NAME, vd, vs2, rs1, N)` so the generated function mutates `vd` in place.
- Uses `__builtin_abort()` for fail-fast reporting.

## Control Flow
`main()` iterates across every test record, loads `rs1`, `vs2`, the mutable destination vector, and the expected result, then runs the generated ternary kernel. After the call it checks all sixteen lanes of `vd`; the first mismatch aborts the process, and a completely clean run returns `0`.

## Dependencies
This file depends on the includer to provide all macro bindings and on the ternary data header to keep the `[rs1, vs2, vd, expect]` layout stable. It also relies on GCC's builtin abort mechanism rather than any external test utility.

## Integration Points
The listed `vx_vmacc-run-1-*` and `vx_vmadd-run-1-*` translation units both end by including this file after they have generated a specific ternary function and chosen a dataset symbol. That makes this harness the final execution bridge into the GCC testsuite runtime.

## Risks
Because `vd` is updated in place, the harness mutates the backing dataset row directly; that is safe only because each dataset record is consumed once. The include-order contract is strict, and a wrong `TEST_RUN` macro would still compile while exercising the wrong kernel. Like the binary harness, this validates values rather than emitted assembly shape.

## Test/Build Signals
There are no local `dg-*` directives here, but every including source is a `dg-do run` test. Success is a zero exit status after all comparisons; failure is immediate `__builtin_abort()` during lane checking.
