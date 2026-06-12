# Research: sources/gcc/gcc/testsuite/gcc.target/i386/pie-copyrelocs-4.c

## Purpose
Check that GOTPCREL is used to access glob_a. In the GCC i386 testsuite, this file is a compile-focused regression for `pie copyrelocs 4` whose main contract is the generated backend shape rather than a full functional workload.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `foo`.
- Code-generation-sensitive attributes in play: `weak`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `foo`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Primary compiler configuration comes from: `"-O2 -fpie"`.
- Effective-target gating depends on: `pie_copyreloc`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Several integration points are x86 function attributes themselves, notably `weak`; these force interaction with backend-specific calling convention, multiversioning, or prologue logic.
- The decisive backend integration signal is the post-build scan for patterns such as `glob_a@GOTPCREL`.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile { target *-*-linux*`.
- Key `dg-options`: `"-O2 -fpie"`.
- Effective-target checks: `pie_copyreloc`.
- `dg-final` scans look for or forbid: `glob_a@GOTPCREL`.
