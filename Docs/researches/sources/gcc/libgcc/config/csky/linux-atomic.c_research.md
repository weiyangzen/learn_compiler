# Research: sources/gcc/libgcc/config/csky/linux-atomic.c

## Purpose
This file implements Linux-targeted atomic builtins for C-SKY. It builds the `__sync_*` family, including subword forms, on top of a kernel compare-and-exchange primitive and the target's endianness/alignment rules.

## Important APIs/Data Structures
Notable macros/constants: HIDDEN, INVERT_MASK_1, INVERT_MASK_2, MASK_1, MASK_2, FETCH_AND_OP_WORD(OP,, NAME_oldval(OP,, NAME_newval(OP,, SUBWORD_SYNC_OP(OP,, OP_AND_FETCH_WORD(OP,.

## Control Flow
Most exported routines are generated from macros. Each operation repeatedly reads the containing word, computes the desired whole-word update for either a fullword or subword lane, and retries through `__kernel_cmpxchg` until the compare-and-swap succeeds or the compare step proves the requested old value no longer matches.

## Dependencies
Relies on a kernel/user ABI compare-and-exchange primitive as the foundation for all generated atomic operations. Uses libgcc builtin atomic intrinsics as its lower layer for mutex implementation or wrapper generation.

## Integration Points
Higher-level runtimes such as libstdc++, libgfortran, or compiler-emitted atomics depend on these entry points to provide target atomic semantics.

## Risks
Atomic correctness depends on alignment, masking, retry behavior, and the memory model of the underlying primitive; subword cases are especially easy to get wrong.

## Test/Build Signals
Primary validation signal is atomic builtin test coverage, including byte/halfword compare-and-swap and lock/unlock behavior under contention.
