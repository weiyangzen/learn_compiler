# Research: sources/gcc/libgcc/config/microblaze/udivsi3.S

## Purpose
This assembly routine implements software unsigned 32-bit division for MicroBlaze as `__udivsi3`. GCC emits it when generated code needs integer division support that is not handled inline by the target.

## Important APIs/Data Structures
The exported entry point is `__udivsi3`. The routine follows the MicroBlaze calling convention documented in the file comments: operands arrive in `r5` and `r6`, the return value is written to `r3`, and scratch state is preserved through stack saves of `r29` to `r31`.

## Control Flow
The function saves its working registers, checks the easy exits first, and then runs a shift/subtract long-division loop. It has dedicated branches for divide-by-zero, equal operands, cases where the divisor is larger than the dividend, and high-bit cases that need explicit unsigned handling. After the iterative loop completes, it restores the saved registers and returns the quotient.

## Dependencies
There are no C-level dependencies. On Linux builds the file emits a `.note.GNU-stack` marker so the helper does not imply an executable stack.

## Integration Points
`__udivsi3` is part of the target libgcc runtime and is called implicitly from compiler-generated code whenever the backend lowers an unsigned divide or modulo to a helper call.

## Risks
The divide-by-zero path returns zero rather than trapping, so callers inherit GCC's helper semantics rather than hardware fault semantics. The algorithm also relies on hand-encoded unsigned comparisons and sign-bit special cases, which are easy to break during maintenance.

## Test/Build Signals
The basic build signal is successful assembly into the MicroBlaze libgcc archive. Runtime validation comes from compiler-generated divide or modulo calls covering zero, equal, smaller-than-divisor, and high-bit-set operands.
