# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vect_smlal_1.c

## Purpose
- intrinsic-specific vector operation coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: test_addS64_tS32_t4, test_addS32_tS16_t8, test_addS16_tS8_t16, test_addS16_tS8_t16_neg0, test_addS16_tS8_t16_neg1, test_addS16_tS8_t16_neg2, test_subS64_tS32_t4, test_subS32_tS16_t8, test_subS16_tS8_t16, test_subS16_tS8_t16_neg0, test_subS16_tS8_t16_neg1, test_subS16_tS8_t16_neg2.
- Assembler patterns/oracles: smlal\tv\[0-9\]+\.2d; smlal2\tv\[0-9\]+\.2d; smlal\tv\[0-9\]+\.4s; smlal2\tv\[0-9\]+\.4s; smlal\tv\[0-9\]+\.8h; smlal\tv\[0-9\]+\.8h (expected 4x); smlal2\tv\[0-9\]+\.8h (expected 4x); smlsl\tv\[0-9\]+\.8h (expected 5x); smlsl2\tv\[0-9\]+\.8h (expected 5x).
- Type aliases introduced locally: S8_t=signed char, S16_t=signed short, S32_t=signed int, S64_t=signed long long, pS8_t=signed char *__restrict__, pS16_t=signed short *__restrict__, pS32_t=signed int *__restrict__, pS64_t=signed long long *__restrict__.
- Local macros shape the test surface: CHECK, SCHECK, UCHECK, NCHECK.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: test_addS64_tS32_t4, test_addS32_tS16_t8, test_addS16_tS8_t16, test_addS16_tS8_t16_neg0, test_addS16_tS8_t16_neg1, test_addS16_tS8_t16_neg2, test_subS64_tS32_t4, test_subS32_tS16_t8.
- The source contains 21 explicit loop(s), which are the vectorizer or runtime-check focal point.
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
- Counted assembler expectations: `smlal\tv\[0-9\]+\.8h` x4; `smlal2\tv\[0-9\]+\.8h` x4; `smlsl\tv\[0-9\]+\.8h` x5; `smlsl2\tv\[0-9\]+\.8h` x5.
- Assembler/body expectations: `smlal\tv\[0-9\]+\.2d`; `smlal2\tv\[0-9\]+\.2d`; `smlal\tv\[0-9\]+\.4s`; `smlal2\tv\[0-9\]+\.4s`; `smlal\tv\[0-9\]+\.8h`; `smlal2\tv\[0-9\]+\.8h`.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
