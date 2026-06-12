# Research: sources/gcc/gcc/testsuite/gcc.target/i386/perm-concat.c

## Purpose
This file is a compile-only GCC i386 testcase for `perm concat`. It is written to make GCC choose a particular x86 lowering, optimization, or attribute handling path and then validates that result through the testsuite harness.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `f`.
- Externally provided or forward-declared call sites: `__builtin_ia32_vpermilpd`.
- Important builtins or intrinsics: `__builtin_ia32_vpermilpd`.
- Code-generation-sensitive attributes in play: `__vector_size__ (16`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `f`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Primary compiler configuration comes from: `"-O -mavx -mfpmath=sse"`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Several integration points are x86 function attributes themselves, notably `__vector_size__ (16`; these force interaction with backend-specific calling convention, multiversioning, or prologue logic.
- Intrinsic and builtin usage ties the testcase directly to GCC's front end to backend lowering path, so failures usually indicate instruction selection or expansion regressions rather than generic C semantics.
- The decisive backend integration signal is the post-build scan for patterns such as `\tvpermilpd\[ \t\]`.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key `dg-options`: `"-O -mavx -mfpmath=sse"`.
- `dg-final` scans look for or forbid: `\tvpermilpd\[ \t\]`.
