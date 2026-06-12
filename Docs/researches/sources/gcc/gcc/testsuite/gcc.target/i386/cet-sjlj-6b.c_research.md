# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-sjlj-6b.c

## Purpose
This translation unit is a configuration wrapper around `cet-sjlj-6a.c`. It sets preprocessor knobs and then reuses shared implementation code so GCC can be tested under a specific x86 option mix or symbol naming variant.

## Important APIs/Data Structures
- No local function bodies are defined in this file; it works through data declarations, macros, or included templates.
- Included files: `cet-sjlj-6a.c`

## Control Flow
There is no standalone local algorithm here. Control flow is inherited from the included shared implementation after template inclusion of `cet-sjlj-6a.c`.

## Dependencies
- Headers/templates: `cet-sjlj-6a.c`
- Compiler options: `-O -maddress-mode=long -fcf-protection -mx32`
- Target gating: `/* { dg-do compile { target { ! ia32 } } } */`; `/* { dg-require-effective-target maybe_x32 } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- The file integrates with a shared source template, so behavior changes can come from either this wrapper or the included implementation fragment.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.
- Most semantics live in an included shared source file, so this wrapper can be misleading if read without the configured template context.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O -maddress-mode=long -fcf-protection -mx32`
- Effective-target requirements: `/* { dg-require-effective-target maybe_x32 } */`
- Final checks: `/* { dg-final { scan-assembler-times "endbr64" 2 } } */`; `/* { dg-final { scan-assembler-times "movq\t\[^\n\]*(?:16\\+buf|buf\\+16)" 1 } } */`; `/* { dg-final { scan-assembler-times "subq\t(?:16\\+buf|buf\\+16)" 1 } } */`; `/* { dg-final { scan-assembler-times "shrl\t\\\$3," 1 } } */`
