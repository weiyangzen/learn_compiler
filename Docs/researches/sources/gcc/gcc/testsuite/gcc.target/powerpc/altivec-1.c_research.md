# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/altivec-1.c

## Purpose
- This file is a GCC target testsuite case for the PowerPC backend, including ISA-specific builtins and code generation. It runs in `run { target { powerpc*-*-* && vmx_hw } }, compile { target { powerpc*-*-* && { ! vmx_hw } } }` mode and concentrates on AltiVec/VMX language support, builtins, vector semantics, and instruction selection.
- The active test flags are `-maltivec`, so the behavior being checked is tied to a specific optimization/ISA configuration.
- The leading source comment frames the intent as: Program to test PowerPC AltiVec instructions..
- The concrete surface under test is the code in `main`.

## Important APIs/data structures
- Functions defined in the file: `main`.
- Declared types and vector forms: `vector int`, `vector float`.
- Macros and compile-time constants: none.
- Builtins, intrinsics, or special runtime hooks: none.
- Included headers or source fragments: `<altivec.h>`; file-scope globals/constants: `a1`, `a2`, `addi`, `avgi`, `f1`, `f2`, `f3`, `addf`, and 4 more.

## Control flow
- Control flow is runtime-driven: `main` executes one or more helper paths, validates results with `abort`/`__builtin_abort`, and treats any mismatch as test failure.
- Source-level branching/iteration is limited but present: `if` appears 3 time(s), `for` 0 time(s), and `while` 0 time(s).

## Dependencies
- Direct source dependencies: headers/fragments `<altivec.h>` and external symbols `abort`.
- Test-harness dependencies from DejaGnu directives: dg-require-effective-target: powerpc_altivec.
- The dependency surface is mostly the target backend itself rather than a large library stack.

## Integration points
- The file integrates with GCC through `gcc.target/powerpc` target-specific expectations; any backend change that affects instruction names, ABI lowering, or builtin expansion can flip this test.

## Risks
- The main maintenance risk is brittleness: exact assembler regexes can fail after harmless instruction renaming, scheduling changes, or alternative-but-correct expansions.
- The test is configuration-sensitive; changing optimization level, CPU/SM selection, or target feature flags may legitimately change the generated form.
- Runtime validation tends to use a small set of hand-picked values, so edge cases outside the sampled inputs may still escape.

## Test/build signals
- Mode and flags: `dg-do` -> `run { target { powerpc*-*-* && vmx_hw } }`, `compile { target { powerpc*-*-* && { ! vmx_hw } } }`; options -> `-maltivec`.
- Target gating: required effective targets `powerpc_altivec`; skip/xfail clauses none.
- End-of-test checks: none.
- Runtime failure is signaled via `abort` or `__builtin_abort`, so any incorrect value path turns directly into a FAIL result.
