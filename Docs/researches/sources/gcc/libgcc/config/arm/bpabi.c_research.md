# Research: sources/gcc/libgcc/config/arm/bpabi.c

## Purpose
Provides a C helper used by ARM BPABI divide/mod wrappers to compute both quotient and remainder for signed 64-bit division.

## Important APIs/Data Structures
Declares external helpers `__divdi3`, `__udivdi3`, and exports `__gnu_ldivmod_helper(long long, long long, long long *)`. The only meaningful data structure is the out-parameter remainder pointer.

## Control Flow
`__gnu_ldivmod_helper` computes the quotient with `__divdi3`, stores `a - b * quotient` through the remainder pointer, and returns the quotient. There are no special cases beyond what `__divdi3` already handles.

## Dependencies
Depends on the existing libgcc signed and unsigned 64-bit division helpers, though only `__divdi3` is used in the function body shown here. It is called from BPABI assembly wrappers like `aeabi_ldivmod`.

## Integration Points
This function is the bridge that lets the BPABI Thumb-1 assembly path obtain both signed quotient and remainder while reusing the generic signed division helper. It is part of ARM libgcc support rather than standalone application logic.

## Risks
Correct remainder semantics depend entirely on `__divdi3` matching BPABI truncation rules, since the remainder is reconstructed from the returned quotient. Because it is a tiny wrapper, bugs are more likely to come from ABI mismatch than from local algorithm complexity.

## Test/Build Signals
Tests should validate quotient and remainder signs for all operand sign combinations and especially near overflow boundaries. Successful integration is also signaled by `aeabi_ldivmod` returning both values correctly when linked against this helper.
