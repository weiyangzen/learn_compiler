# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect_saddl_1.c

## Purpose
- intrinsic-specific vector operation coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: test_addl_S64_S32_4, test_addl_S64_S32_4_neg0, test_addl_S64_S32_4_neg1, test_addl_S32_S16_8, test_addl_S16_S8_16, test_addl_U64_U32_4, test_addl_U32_U16_8, test_addl_U16_U8_16, test_subl_S64_S32_4, test_subl_S64_S32_4_neg0, test_subl_S64_S32_4_neg1, test_subl_S64_S32_4_neg2.
- Assembler patterns/oracles: saddl\tv\[0-9\]+\.4s,\ v\[0-9\]+\.4h,\ v\[0-9\]+\.4h; saddl2\tv\[0-9\]+\.4s,\ v\[0-9\]+\.8h,\ v\[0-9\]+\.8h; saddl\tv\[0-9\]+\.8h,\ v\[0-9\]+\.8b,\ v\[0-9\]+\.8b; saddl2\tv\[0-9\]+\.8h,\ v\[0-9\]+\.16b,\ v\[0-9\]+\.16b; uaddl\tv\[0-9\]+\.2d,\ v\[0-9\]+\.2s,\ v\[0-9\]+\.2s; saddl\tv\[0-9\]+\.2d,\ v\[0-9\]+\.2s,\ v\[0-9\]+\.2s (expected 2x); saddl2\tv\[0-9\]+\.2d,\ v\[0-9\]+\.4s,\ v\[0-9\]+\.4s (expected 2x); ssubl\tv\[0-9\]+\.2d,\ v\[0-9\]+\.2s,\ v\[0-9\]+\.2s (expected 5x); ssubl2\tv\[0-9\]+\.2d,\ v\[0-9\]+\.4s,\ v\[0-9\]+\.4s (expected 5x).
- Type aliases introduced locally: S8_t=signed char, S16_t=signed short, S32_t=signed int, S64_t=signed long long, pS8_t=signed char *__restrict__, pS16_t=signed short *__restrict__, pS32_t=signed int *__restrict__, pS64_t=signed long long *__restrict__.
- Local macros shape the test surface: CHECK, NCHECK, SCHECK, UCHECK.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: test_addl_S64_S32_4, test_addl_S64_S32_4_neg0, test_addl_S64_S32_4_neg1, test_addl_S32_S16_8, test_addl_S16_S8_16, test_addl_U64_U32_4, test_addl_U32_U16_8, test_addl_U16_U8_16.
- The source contains 19 explicit loop(s), which are the vectorizer or runtime-check focal point.
- Conditional checks appear 2 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.
- Failure paths terminate immediately through `abort`/`__builtin_abort`, which keeps the runtime oracle simple.

## Dependencies
- DejaGnu harness directives constrain execution and options: dg-do run; dg-options "-O3 -fno-inline -save-temps -fno-vect-cost-model -fno-ipa-icf".
- Target feature gating is explicit via `#pragma GCC target`: +nosve.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.
- Runtime integration includes libgcc/libc support for the generated binary and stable execution semantics on AArch64 hardware or simulator.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Execute tests can miss latent codegen issues if the chosen input values do not cover corner cases such as signed overflow boundaries or NaN behavior.
- Feature gating assumes a non-SVE code path; target-default changes could invalidate the intended backend path.

## Test/Build Signals
- Harness mode/options: dg-do run; dg-options "-O3 -fno-inline -save-temps -fno-vect-cost-model -fno-ipa-icf".
- Counted assembler expectations: `saddl\tv\[0-9\]+\.2d,\ v\[0-9\]+\.2s,\ v\[0-9\]+\.2s` x2; `saddl2\tv\[0-9\]+\.2d,\ v\[0-9\]+\.4s,\ v\[0-9\]+\.4s` x2; `ssubl\tv\[0-9\]+\.2d,\ v\[0-9\]+\.2s,\ v\[0-9\]+\.2s` x5; `ssubl2\tv\[0-9\]+\.2d,\ v\[0-9\]+\.4s,\ v\[0-9\]+\.4s` x5.
- Assembler/body expectations: `saddl\tv\[0-9\]+\.4s,\ v\[0-9\]+\.4h,\ v\[0-9\]+\.4h`; `saddl2\tv\[0-9\]+\.4s,\ v\[0-9\]+\.8h,\ v\[0-9\]+\.8h`; `saddl\tv\[0-9\]+\.8h,\ v\[0-9\]+\.8b,\ v\[0-9\]+\.8b`; `saddl2\tv\[0-9\]+\.8h,\ v\[0-9\]+\.16b,\ v\[0-9\]+\.16b`; `uaddl\tv\[0-9\]+\.2d,\ v\[0-9\]+\.2s,\ v\[0-9\]+\.2s`; `uaddl2\tv\[0-9\]+\.2d,\ v\[0-9\]+\.4s,\ v\[0-9\]+\.4s`.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
