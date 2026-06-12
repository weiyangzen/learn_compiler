# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/len_mf8.c

## Purpose
This file is the minimal lowering test for `svlen` on `svmfloat8_t` values. It contains a single `TEST_REDUCTION_X` wrapper, `len_x0_mf8`, whose purpose is to show that both the typed and overloaded forms return a scalar element-count via `cntb`.

## Important APIs/Data Structures
The important APIs are `svlen_mf8`, `svlen` and the `TEST_REDUCTION_X` macro from `test_sve_acle.h`. The only material data structures are a source vector of type `svmfloat8_t` and a `uint64_t` result placed in `x0`.

## Control Flow
Control flow is deliberately tiny: the macro emits one function, the function calls `svlen_*` and `svlen`, and the trailing DejaGnu pass checks that the body is just `cntb` followed by `ret`.

## Dependencies
The dependency surface is limited to `test_sve_acle.h`, the SVE ACLE header set, and the GCC testsuite body checker named in `check-function-bodies "**" "" "-DCHECK_ASM"`.

## Integration Points
This reportable integration point is intrinsic lowering for vector-length introspection: the front end must map the overloaded `svlen` call to the same AArch64 count instruction as the typed spelling for this element width.

## Risks
Coverage is intentionally narrow. The file proves only the canonical mnemonic selection for one width, not cross-width aliasing, constant folding around the result, or any runtime dependence on the actual hardware vector length.

## Test/Build Signals
The build/test signal is strong but narrow: successful compilation plus `check-function-bodies "**" "" "-DCHECK_ASM"` confirms the expected `cntb` emission. Because there is only one wrapper and no execution step, regressions outside pure codegen text are invisible here.
