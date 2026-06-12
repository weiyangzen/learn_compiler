# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bcd-4.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `run` mode and concentrates on BCD builtin lowering and instruction selection.
- The active test flags are `-mdejagnu-cpu=power9 -O2 -save-temps`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The concrete surface under test is the code in `convert_vec_char`, `maxbcd`, `num2bcd`, `main`.

## Important APIs/data structures
- Functions defined in the file: `convert_vec_char`, `maxbcd`, `num2bcd`, `main`.
- Declared types and vector forms: `union conv_t`, `vector  unsigned`, `vector  long`, `vector unsigned`.
- Macros and compile-time constants: `DEBUG`, `BCD_POS0`, `BCD_POS1`, `BCD_NEG`.
- Builtins, intrinsics, or special runtime hooks: `__builtin_bcdadd`, `__builtin_bcdsub`, `__builtin_bcdadd_ofl`, `__builtin_bcdsub_ofl`, `__builtin_bcdinvalid`, `__builtin_invalid`, `__builtin_bcdcmpeq`, `__builtin__bcdcmpeq`, and 11 more.
- Included headers or source fragments: `<altivec.h>`, `<stdio.h>`; file-scope globals/constants: none.

## Control flow
- Control flow is runtime-driven: `main` executes one or more helper paths, validates results with `abort`/`__builtin_abort`, and treats any mismatch as test failure.
- Source-level branching/iteration is limited but present: `if` appears 80 time(s), `for` 11 time(s), and `while` 0 time(s).

## Dependencies
- Direct source dependencies: headers/fragments `<altivec.h>`, `<stdio.h>` and external symbols none.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: int128, p9vector_hw.
- Backend-specific lowering depends on compiler support for `__builtin_bcdadd`, `__builtin_bcdsub`, `__builtin_bcdadd_ofl`, `__builtin_bcdsub_ofl`, `__builtin_bcdinvalid`, `__builtin_invalid`, `__builtin_bcdcmpeq`, `__builtin__bcdcmpeq`, and 11 more.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.
- Integration with the assembler output validator is explicit: `{ scan-assembler-times {\mbcdadd\M} 5 }`, `{ scan-assembler-times {\mbcdsub\M} 20 }`, `{ scan-assembler-times {\mbcds\M} 2 }`, `{ scan-assembler-times {\mdenbcdq\M} 1 }`.
- It also sits on the builtin front-end to backend boundary through `__builtin_bcdadd`, `__builtin_bcdsub`, `__builtin_bcdadd_ofl`, `__builtin_bcdsub_ofl`, `__builtin_bcdinvalid`, `__builtin_invalid`, and 13 more.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Runtime validation tends to use a small set of hand-picked values, so edge cases outside the sampled inputs may still escape.

## Test/build signals
- Mode and flags: `dg-do` -> `run`; options -> `-mdejagnu-cpu=power9 -O2 -save-temps`.
- Target gating: required effective targets `int128`, `p9vector_hw`; skip/xfail clauses none.
- End-of-test checks: `{ scan-assembler-times {\mbcdadd\M} 5 }`, `{ scan-assembler-times {\mbcdsub\M} 20 }`, `{ scan-assembler-times {\mbcds\M} 2 }`, `{ scan-assembler-times {\mdenbcdq\M} 1 }`.
- Runtime failure is signaled via `abort` or `__builtin_abort`, so any incorrect value path turns directly into a FAIL result.
