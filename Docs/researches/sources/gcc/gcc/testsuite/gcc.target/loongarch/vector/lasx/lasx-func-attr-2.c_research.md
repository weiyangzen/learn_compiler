# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-func-attr-2.c

## Purpose
This negative compile test verifies that a function-level target attribute can disable LASX builtins even when the file is compiled with `-mlasx`. It guards the per-function ISA override behavior.

## Important APIs/Data Structures
- `v8i32` is a 256-bit integer vector typedef.
- External vectors `a`, `b`, and `c` provide operands and a destination.
- `test()` is marked `__attribute__ ((target ("no-lasx")))` and calls `__builtin_lasx_xvadd_w`.

## Control Flow
The function body is trivial, but the important flow is semantic:
1. TU-level options enable LASX.
2. Function-level attribute disables LASX for `test`.
3. The builtin call is parsed in a context where LASX is unavailable.
4. The testsuite expects a compile-time error.

## Dependencies
- GCC target attribute support.
- LoongArch LASX builtin availability checks.
- `dg-error` matching in the testsuite harness.

## Integration Points
- Connects attribute-driven option state to builtin enablement diagnostics.
- Ensures the compiler does not silently accept LASX builtins in a `no-lasx` function and emit inconsistent code.

## Risks
- Diagnostic text is part of the contract, so wording changes can break the test even if semantics stay correct.
- It only covers a direct builtin call; other LASX spellings or intrinsics may need separate coverage.

## Test/Build Signals
- Expected error: built-in function `__builtin_lasx_xvadd_w` is not enabled.
- `-O2 -mlasx` establishes the baseline that the attribute then overrides.
