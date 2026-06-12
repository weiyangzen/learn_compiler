# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/float-point-frm-run.h

## Purpose
This runtime test checks observable FRM behavior, not just code shape. It uses helper routines that read and write the scalar FRM CSR to verify that RVV `_rm` intrinsics leave the architectural state expected by the ABI and intrinsic contract.

## Important APIs/data structures
Compiler builtins under test: `__builtin_abort`. Defined functions: `assert_equal`, `get_frm`, `set_frm`.

## Control flow
The file defines 3 top-level function(s): `assert_equal`, `get_frm`, `set_frm`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated. The file also contains 1 conditional check(s), typically for runtime validation or abort-on-mismatch behavior.

## Dependencies


## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. They are tightly coupled to CSR-management logic for FRM or VXRM, so register allocation, scheduler motion, and instruction-combining passes all influence the final result.

## Risks
CSR-management bugs are a key risk here: missing saves, redundant restores, or leaked rounding mode changes can produce either wrong answers or unnecessary serialization. Because this file is a helper header, small changes can fan out into multiple tests that assume its exact helper semantics or clobber list.

## Test/build signals
The file relies on the default testsuite compile path with no extra signal beyond successful processing.
