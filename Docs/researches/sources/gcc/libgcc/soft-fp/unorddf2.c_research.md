# Research: sources/gcc/libgcc/soft-fp/unorddf2.c

## Purpose
Implements `__unorddf2`, the libgcc helper that reports whether either `double-precision` operand is unordered with respect to the other, meaning at least one operand is a NaN.

## Important APIs/data structures
The exported API is `__unorddf2(DFtype a, DFtype b)` returning `CMPtype`. Internally the file uses `FP_DECL_EX`, `FP_DECL_D` for raw operand temporaries, `FP_UNPACK_RAW_D` for bit decomposition, and `FP_CMP_UNORD_D` for the actual unordered test.

## Control flow
The function initializes exception state, unpacks both inputs in raw form, asks the shared comparator whether the pair is unordered, handles any resulting exceptions, and returns the comparison flag. The raw path is sufficient because unordered detection only needs direct access to exponent/fraction encodings.

## Dependencies
Depends on `soft-fp.h` plus `double.h`. The interesting semantics come from `_FP_CMP_UNORD` in `op-common.h`, including denormal checks and signaling-NaN exception behavior.

## Integration points
`__unorddf2` is a compiler-visible runtime helper used by language front ends and expander logic when an unordered floating comparison cannot be expressed directly in the target ISA.

## Risks
Signaling NaNs can raise invalid exceptions as a side effect of what looks like a boolean predicate. That behavior is correct for IEEE-aware callers, but it makes this helper sensitive to target exception policy and to any raw-layout bug in the format header.

## Test/build signals
Using `FP_INIT_EXCEPTIONS` instead of `FP_INIT_ROUNDMODE` is a useful cue that the file cares about trap delivery but not rounding. There are no local self-checks; confidence depends on shared comparison coverage in the soft-fp runtime.
