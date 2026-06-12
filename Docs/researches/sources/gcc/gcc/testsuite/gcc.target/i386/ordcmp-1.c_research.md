# Research: sources/gcc/gcc/testsuite/gcc.target/i386/ordcmp-1.c

## Purpose
This file is a compile-only GCC i386 testcase for `ordcmp 1`. It is written to make GCC choose a particular x86 lowering, optimization, or attribute handling path and then validates that result through the testsuite harness.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `f1`, `f2`, `f3`, `f4`.
- Externally provided or forward-declared call sites: `_mm_cmpord_ss`, `_mm_cmpord_ps`, `_mm_cmpord_sd`, `_mm_cmpord_pd`.
- Important builtins or intrinsics: `_mm_cmpord_ss`, `_mm_cmpord_ps`, `_mm_cmpord_sd`, `_mm_cmpord_pd`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `f1`, `f2`, `f3`, `f4`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Direct includes: `<emmintrin.h>`.
- Primary compiler configuration comes from: `"-O2 -msse2"`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Intrinsic and builtin usage ties the testcase directly to GCC's front end to backend lowering path, so failures usually indicate instruction selection or expansion regressions rather than generic C semantics.
- The decisive backend integration signal is the post-build scan for patterns such as `cmpordss`, `cmpordps`, `cmpordsd`, `cmpordpd`, `cmpunordss`, `cmpunordps`, `cmpunordsd`, `cmpunordpd`.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key `dg-options`: `"-O2 -msse2"`.
- `dg-final` scans look for or forbid: `cmpordss`, `cmpordps`, `cmpordsd`, `cmpordpd`, `cmpunordss`, `cmpunordps`, `cmpunordsd`, `cmpunordpd`.
