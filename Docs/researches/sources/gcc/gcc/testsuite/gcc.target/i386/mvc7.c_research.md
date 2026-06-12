# Research: sources/gcc/gcc/testsuite/gcc.target/i386/mvc7.c

## Purpose
Verify that foo clones are not numbered. In the GCC i386 testsuite, this file is a compile-focused regression for `mvc7` whose main contract is the generated backend shape rather than a full functional workload.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `main`.
- Externally provided or forward-declared call sites: `foo`.
- Code-generation-sensitive attributes in play: `target_clones("avx","default","arch=slm","arch=core-avx2"`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `main`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- IFUNC support is an explicit harness dependency through: `""`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Several integration points are x86 function attributes themselves, notably `target_clones("avx","default","arch=slm","arch=core-avx2"`; these force interaction with backend-specific calling convention, multiversioning, or prologue logic.
- Multiversioning support is part of the contract here, so symbol resolution, clone generation, and indirect dispatch are as important as the function body itself.
- The decisive backend integration signal is the post-build scan for patterns such as `foo\.resolver,`, `foo\.default\[,@\]`, `foo\.avx\[,@\]`, `foo\.arch_core_avx2\[,@\]`, `foo\.arch_slm\[,@\]`, `foo,foo\.resolver`.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.
- Function multiversioning tests depend on loader, resolver, and target availability details, so they can expose environment issues as well as compiler regressions.

## Test/Build Signals
- DejaGNU mode: `compile`.
- IFUNC gating is requested with: `""`.
- `dg-final` scans look for or forbid: `foo\.resolver,`, `foo\.default\[,@\]`, `foo\.avx\[,@\]`, `foo\.arch_core_avx2\[,@\]`, `foo\.arch_slm\[,@\]`, `foo,foo\.resolver`.
