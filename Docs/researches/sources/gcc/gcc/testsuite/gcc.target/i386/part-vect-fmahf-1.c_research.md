# Research: sources/gcc/gcc/testsuite/gcc.target/i386/part-vect-fmahf-1.c

## Purpose
This file is a compile-only GCC i386 testcase for `part vect fmahf 1`. It is written to make GCC choose a particular x86 lowering, optimization, or attribute handling path and then validates that result through the testsuite harness.

## Important APIs/Data Structures
- Defined functions and test entrypoints: `fma_v4hf`, `fnma_v4hf`, `fms_v4hf`, `fnms_v4hf`, `fma_v2hf`, `fnma_v2hf`, `fms_v2hf`, `fnms_v2hf`.
- Named types or data containers: `c`.
- Code-generation-sensitive attributes in play: `__vector_size__ (8`, `__vector_size__ (4`.

## Control Flow
- DejaGNU compiles the file with its declared options but does not execute it, so the source is intentionally shaped for backend observability rather than runtime coverage.
- The main control surface is `fma_v4hf`, `fnma_v4hf`, `fms_v4hf`, `fnms_v4hf`, `fma_v2hf`, `fnma_v2hf`, `fms_v2hf`, `fnms_v2hf`, which encode the operation or attribute combination GCC must lower.
- After compilation, `dg-final` directives scan the assembler or dumps for specific instruction forms, counts, or forbidden fallback sequences.

## Dependencies
- Primary compiler configuration comes from: `"-O2 -mavx512fp16 -mavx512vl"`.

## Integration Points
- The file plugs into the GCC testsuite through DejaGNU directives that select the target environment, optimization level, and pass/fail mechanism for this exact x86 regression shape.
- Several integration points are x86 function attributes themselves, notably `__vector_size__ (8`, `__vector_size__ (4`; these force interaction with backend-specific calling convention, multiversioning, or prologue logic.
- The decisive backend integration signal is the post-build scan for patterns such as `vfmadd132ph\[^\n\r\]*xmm\[0-9\]`, `vfnmadd132ph\[^\n\r\]*xmm\[0-9\]`, `vfmsub132ph\[^\n\r\]*xmm\[0-9\]`, `vfnmsub132ph\[^\n\r\]*xmm\[0-9\]`.

## Risks
- Assembler and dump regexes are brittle, so harmless mnemonic spelling, operand formatting, or scheduling changes can fail the test without a real semantic regression.

## Test/Build Signals
- DejaGNU mode: `compile`.
- Key `dg-options`: `"-O2 -mavx512fp16 -mavx512vl"`.
- `dg-final` scans look for or forbid: `vfmadd132ph\[^\n\r\]*xmm\[0-9\]`, `vfnmadd132ph\[^\n\r\]*xmm\[0-9\]`, `vfmsub132ph\[^\n\r\]*xmm\[0-9\]`, `vfnmsub132ph\[^\n\r\]*xmm\[0-9\]`.
