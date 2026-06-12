# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-55.c

## Purpose
This PR `libgcc/113604` file exercises remainder operations across several wide widths and signedness combinations. It validates `%` for signed 513-bit, unsigned 512-bit, and unsigned 256-bit values with exact expected remainders.

## Important APIs/Data Structures
The file defines three helpers: `foo(signed _BitInt(513), signed _BitInt(513))`, `bar(unsigned _BitInt(512), unsigned _BitInt(512))`, and `baz(unsigned _BitInt(256), unsigned _BitInt(256))`. There are no structs or globals; each helper is a direct modulo wrapper.

## Control Flow
`main` conditionally runs the 513-bit, 512-bit, and 256-bit sections. Each section evaluates several fixed modulus expressions and aborts unless every remainder matches its hard-coded expected value.

## Dependencies
The regression depends on wide signed and unsigned division/modulo support, usually crossing into libgcc helper code on some targets. It is built as C23 with `-pedantic-errors`.

## Integration Points
This test guards the correctness of the runtime arithmetic helpers and the compiler’s choice of helper or inline expansion for wide remainder expressions.

## Risks
Modulo is especially sensitive to quotient rounding rules for signed values and normalization for large unsigned divisors. A wrong convention or truncated intermediate will change the remainder even if division mostly looks correct.

## Test/Build Signals
Success signal: every modulo comparison in `main` passes. Build signal: each helper and its checks are independently width-gated.
