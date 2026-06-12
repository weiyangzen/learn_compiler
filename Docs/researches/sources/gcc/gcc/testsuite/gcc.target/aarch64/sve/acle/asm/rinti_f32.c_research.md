# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/rinti_f32.c

## Purpose
Checks that `rinti_f32` lowers 32-bit float ACLE calls to `frinti` for the round to integral using current mode operation, with the expected predication and register-tying sequences.

## Important APIs/Data Structures
- Exercises the `rinti` intrinsic family.
- Uses `TEST_UNIFORM_Z` so every generated function returns the destination SVE vector register.
- Coverage includes the forms present in the file: _m_, _x_, _z_.

## Control Flow
- Macro-generated functions are arranged by operand tying: tied destination/source, untied destination/source, and where applicable `ptrue`-driven overload coverage.
- Predicated `_z` cases require a `movprfx` seeded with `p0/z`; `_m` and `_x` cases check whether the compiler can issue `frinti` directly or must copy first.
- Additional `svptrue_b*` cases confirm that canonical all-true predicates still lower through the same overload path.

## Dependencies
- Includes `test_sve_acle.h`, which supplies `PROTO`, `INVOKE`, and the shared SVE argument layout.
- Uses the GCC testsuite `check-function-bodies` driver to compare generated assembly against the block comments.

## Integration Points
- Exercises ACLE frontend name resolution under both typed and overloaded spellings.
- Checks backend codegen for `frinti` on 32-bit float element widths.

## Risks
- Small changes in predication lowering can introduce `movprfx` in the wrong form or omit it where required.
- The regex is intentionally tight around operand ties, so harmless register reshuffles can still trigger test churn.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: bodies center on `frinti` with `movprfx` only in zeroing/untied cases.
- Harness macros used: TEST_UNIFORM_Z.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: rinti_f32_m_tied12, rinti_f32_m_tied1, rinti_f32_m_tied2, rinti_f32_m_untied, rinti_f32_z_tied1, rinti_f32_z_untied, ....
