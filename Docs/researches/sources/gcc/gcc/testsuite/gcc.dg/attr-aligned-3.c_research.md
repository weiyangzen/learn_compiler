# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-aligned-3.c

## Purpose
This compile-only regression test checks the diagnostic bounds for excessively large alignment requests on targets that use the standard ELF object-file alignment limit. It specifically protects the correctness of the reported maximum value.

## Important APIs/Data Structures
- `Macro `POWALIGN(N)` building extremely large power-of-two alignments from 64-bit shifts.`
- `Typedef and object declarations at and beyond the known ELF/object-file maximum.`
- `Separate diagnostics for GCC-internal maximum alignment versus object-file maximum alignment.`

## Control Flow
The file first declares a type at the maximum accepted power-of-two alignment, then declares larger aligned types and objects that must fail. The expected errors distinguish requests that exceed GCC's general maximum from those that exceed the object-file maximum for emitted objects.

## Dependencies
Target/runtime gating comes from `dg-require-effective-target size32plus `. Important harness options: `dg-options "" `.

## Integration Points
It exercises constant folding for alignment expressions, target object-file limits, and diagnostic text generation in the attribute handler. The opening source comment frames the testcase as: PR c/89812 - incorrect maximum in error: requested alignment '536870912' exceeds maximum 2147483648 Limit to ELF targets that are known to use MAX_OFILE_ALIGNMENT (1 << 28) * BITS_PER_UNIT. { dg-do compile { target { { *-*-elf* *-*-gnu* *-*-solaris2.* } && { ! avr*-*-* } } } } { dg-require-effective-target size32plus } { dg-options "" }.

## Risks
Maximum-alignment math depends on host and target constants, so off-by-one or unit-conversion bugs can easily surface here.

## Test/Build Signals
The primary harness mode is `dg-do compile { target { { *-*-elf* *-*-gnu* *-*-solaris2.* `. Diagnostic matching is part of the pass condition via 12 expected error annotation(s).
