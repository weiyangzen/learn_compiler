# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/return_address_sign_b_3.c

## Purpose
- pointer-authentication return-address signing coverage; the source comment describes it as testing the disable of return address signing.. It centers on top-level functions `__attribute__`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `__attribute__`
- Referenced external or forward-declared functions: `bar`
- Attributes or ABI markers: `target ("arch=armv8.3-a,branch-protection=pac-ret+b-key"`, `target ("arch=armv8.3-a,branch-protection=none"`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-O2 -mbranch-protection=pac-ret+leaf+b-key" }`
- Referenced call targets or helper APIs: `bar`, `target`, `func1_leaf`, `func2_none`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Also integrates with ABI-specific backend logic via attributes such as `target ("arch=armv8.3-a,branch-protection=pac-ret+b-key"`, `target ("arch=armv8.3-a,branch-protection=none"`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2 -mbranch-protection=pac-ret+leaf+b-key" }`; `{ dg-require-effective-target lp64 }`; `{ dg-final { scan-assembler-not "pacibsp" } }`; `{ dg-final { scan-assembler-not "autibsp" } }`; `{ dg-final { scan-assembler-not "retab" } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-not "pacibsp" } }`; `{ dg-final { scan-assembler-not "autibsp" } }`; `{ dg-final { scan-assembler-not "retab" } }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
