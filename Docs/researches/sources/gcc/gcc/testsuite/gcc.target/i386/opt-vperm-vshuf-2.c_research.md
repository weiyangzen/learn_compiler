# Research: sources/gcc/gcc/testsuite/gcc.target/i386/opt-vperm-vshuf-2.c

## Purpose
This file is a compile-only GCC i386 testcase for `opt vperm vshuf 2`. It is written to make GCC choose a particular x86 lowering, optimization, or attribute handling path and then validates that result through the testsuite harness.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `perm0`, `perm1`, `perm2`, `perm3`, `perm4`, `perm5`, `perm6`, `perm7`, `perm8`, `perm9`.
- Externally provided or forward-declared call sites: `_mm256_permute2x128_si256`, `_mm256_permute2f128_pd`, `_mm256_permute2f128_ps`, `_mm256_permute2f128_si256`.
- Important builtins or intrinsics: `_mm256_permute2x128_si256`, `_mm256_permute2f128_pd`, `_mm256_permute2f128_ps`, `_mm256_permute2f128_si256`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `perm0`, `perm1`, `perm2`, `perm3`, `perm4`, `perm5`, `perm6`, `perm7`, `perm8`, `perm9`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Primary compiler configuration comes from: `"-Ofast -march=sapphirerapids"`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Intrinsic and builtin usage ties the testcase directly to GCC's front end to backend lowering path, so failures usually indicate instruction selection or expansion regressions rather than generic C semantics.
- The decisive backend integration signal is the post-build scan for patterns such as `vmovaps`, `vblendps`, `vperm2i128`, `vperm2f128`.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key `dg-options`: `"-Ofast -march=sapphirerapids"`.
- `dg-final` scans look for or forbid: `vmovaps`, `vblendps`, `vperm2i128`, `vperm2f128`.
