# Research: sources/gcc/libgcc/config/nds32/lib2csrc-mculib/_clzdi2.c

## Purpose
This file implements `__clzdi2`, the 64-bit count-leading-zeros helper for NDS32 mculib targets.

## Important APIs/Data Structures
The only API is `int __clzdi2(long long val)`. Its only dependency is the external helper `int __clzsi2(int val)`.

## Control Flow
The function checks whether the upper 32 bits of the 64-bit input are non-zero. If they are, it returns `__clzsi2(val >> 32)`. Otherwise it counts leading zeros in the low 32-bit half and adds 32, which is the standard two-word decomposition for CLZ on a 32-bit target.

## Dependencies
It depends on a working `__clzsi2` implementation and on C shifts producing the expected word split for the target ABI.

## Integration Points
`__clzdi2` is a libgcc builtin support routine used when GCC lowers 64-bit leading-zero operations on a machine that only has a 32-bit primitive helper.

## Risks
The implementation assumes a 64-bit `long long` split into two 32-bit halves and that the compiler preserves the intended semantics of right shifts and narrowing through the helper call. If `__clzsi2` has undefined behavior for zero, this routine inherits that contract on zero low-half inputs.

## Test/Build Signals
The main signals are successful linkage against `__clzsi2` and runtime checks for `0`, `1`, `1ULL << 63`, and values whose high half is zero versus non-zero.
