# Research: sources/gcc/libgcc/config/alpha/qrnnd.S

## Purpose
This assembly file implements `__udiv_qrnnd`, a low-level quotient/remainder helper used by multiprecision arithmetic on Alpha.

## Important APIs/Data Structures
The API is `__udiv_qrnnd(rem_ptr, n1, n0, d)`, returning the quotient in `$0` and storing the remainder through `rem_ptr`. The algorithm uses two paths depending on whether the divisor is “large”.

## Control Flow
The normal path performs an unrolled shift/subtract division loop with 16 outer iterations, processing four quotient bits per iteration. The `largedivisor` path first halves the divisor and dividend state to avoid overflow, runs a similar loop, and then repairs the result if the original divisor was odd. VMS builds get alternate entry/descriptor decoration.

## Dependencies
It depends on Alpha assembler syntax and ABI conventions, plus optional VMS procedure-descriptor directives.

## Integration Points
This is a classic libgcc/GMP-style arithmetic primitive that other runtime arithmetic code can call when native division support is insufficient or when a canonical helper is preferred.

## Risks
It is hand-optimized assembly with separate VMS/ELF handling, so portability and maintainability are the main risks. Any calling-convention mismatch would silently corrupt quotient or remainder results.

## Test/Build Signals
Good signals are quotient/remainder identity checks across small divisors, large divisors, and odd-divisor cases, plus successful symbol generation for both ELF and VMS object formats.
