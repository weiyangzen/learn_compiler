# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/rintz_f16.c

## Purpose
Checks that `rintz_f16` lowers 16-bit float ACLE calls to `frintz` for the round toward zero operation, with the expected predication and register-tying sequences.

## Important APIs/Data Structures
- Exercises the `rintz` intrinsic family.
- Uses `TEST_UNIFORM_Z` so every generated function returns the destination SVE vector register.
- Coverage includes the forms present in the file: _m_, _x_, _z_.

## Control Flow
- Macro-generated functions are arranged by operand tying: tied destination/source, untied destination/source, and where applicable `ptrue`-driven overload coverage.
- Predicated `_z` cases require a `movprfx` seeded with `p0/z`; `_m` and `_x` cases check whether the compiler can issue `frintz` directly or must copy first.
- Additional `svptrue_b*` cases confirm that canonical all-true predicates still lower through the same overload path.

## Dependencies
- Includes `test_sve_acle.h`, which supplies `PROTO`, `INVOKE`, and the shared SVE argument layout.
- Uses the GCC testsuite `check-function-bodies` driver to compare generated assembly against the block comments.

## Integration Points
- Exercises ACLE frontend name resolution under both typed and overloaded spellings.
- Checks backend codegen for `frintz` on 16-bit float element widths.

## Risks
- Small changes in predication lowering can introduce `movprfx` in the wrong form or omit it where required.
- The regex is intentionally tight around operand ties, so harmless register reshuffles can still trigger test churn.

## Test/Build Signals
- /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */
- Expected assembly signal: bodies center on `frintz` with `movprfx` only in zeroing/untied cases.
- Harness macros used: TEST_UNIFORM_Z.
- Direct includes: #include "test_sve_acle.h".
- Named asm-check blocks begin with: rintz_f16_m_tied12, rintz_f16_m_tied1, rintz_f16_m_tied2, rintz_f16_m_untied, rintz_f16_z_tied1, rintz_f16_z_untied, ....
