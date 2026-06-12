# Research: sources/gcc/gcc/testsuite/c-c++-common/scal-to-vec2.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets vector-language extensions and conversion/shuffle diagnostics or execution.

## Important APIs/Data Structures
- Locally defined functions: `fv1`, `fv2`.
- Attributes appear in the source, including `vector_size(16`.

## Control Flow
- Local function flow summary: `fv1`: calls `f`, `g`. `fv2`: calls `f`, `g`.

## Dependencies
- Target/harness gating appears via directives such as `dg-options "-mabi=altivec" { target { { powerpc*-*-linux*`; `dg-options "-msse2" { target { i?86-*-* x86_64-*-*`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-options "-fno-common" { target hppa*-*-hpux*`; `dg-options "-mabi=altivec" { target { { powerpc*-*-linux*`; `dg-options "-msse2" { target { i?86-*-* x86_64-*-*`; `dg-prune-output "non-standard ABI extension"`.

## Risks
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Option signals: `dg-options "-fno-common" { target hppa*-*-hpux*`; `dg-options "-mabi=altivec" { target { { powerpc*-*-linux*`; `dg-options "-msse2" { target { i?86-*-* x86_64-*-*`.
