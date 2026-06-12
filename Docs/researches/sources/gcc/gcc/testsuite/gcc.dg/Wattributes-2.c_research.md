# Research: sources/gcc/gcc/testsuite/gcc.dg/Wattributes-2.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- Compile-only regression test for GCC attribute diagnostics.
- It is a minimal front-end diagnostic check around recognized, unrecognized, or conflicting attributes.

## Important APIs/Data Structures
- Functions under test: __attribute__.
- Attributes in play: dj, unrecognized.

## Control Flow
- The file is mostly declaration-driven: it declares one or more attributes on functions, objects, or fields and expects the front end to either accept them silently or emit a specific warning.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- These cases integrate primarily with attribute parsing, canonical type construction, alias or ifunc resolution, and diagnostic option handling.

## Risks
- Many assertions are negative (`dg-bogus`), so a regression can appear as a new false positive even when the code shape still compiles.
- Attribute diagnostics are wording-sensitive and can shift when the compiler changes how it prints normalized attribute or type forms.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Diagnostic expectations present: bogus=2.
