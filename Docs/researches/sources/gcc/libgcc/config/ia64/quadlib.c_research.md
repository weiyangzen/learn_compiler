# Research: sources/gcc/libgcc/config/ia64/quadlib.c

## Purpose
Supplies small long-double comparison helpers on IA-64 by wrapping a shared comparator routine with the truth conventions expected by libgcc support functions.

## Important APIs/Data Structures
The central dependency is external `_U_Qfcmp(long double, long double, int)`. Local wrappers expose `_U_Qfeq`, `_U_Qfne`, `_U_Qfgt`, `_U_Qfge`, `_U_Qflt`, `_U_Qfle`, and `_U_Qfcomp`.

## Control Flow
Each helper forwards the two operands plus a mode constant to `_U_Qfcmp` and translates its result into the boolean or three-way comparison convention expected by the public wrapper. `_U_Qfcomp` checks equality first and then picks `1` or `-1` for non-equal values.

## Dependencies
Depends entirely on `_U_Qfcmp` being provided elsewhere in the IA-64 long-double runtime support stack.

## Integration Points
These wrappers are part of libgcc’s long-double runtime ABI, allowing compiler-generated comparison helpers to share one lower-level comparator implementation.

## Risks
The magic mode constants are opaque locally, so correctness is inseparable from `_U_Qfcmp` semantics. If that interface changes, every exported wrapper can silently invert outcomes.

## Test/Build Signals
Build signals are simple linkage against a provider for `_U_Qfcmp`. Runtime signals are correct long-double relation results, especially equality and ordered three-way comparison.
