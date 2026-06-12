# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-1-le-folded.c

## Purpose
This compile-only wrapper includes `builtins-1.fold.h` under a specific endian/target configuration to ensure the overload set still folds and compiles.

## Important APIs/Data Structures
- Defined entry points: No standalone entry points are defined in this file; it is intended to be included or consumed by another testsuite translation unit.
- Key builtins/intrinsics: None in this file.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
There is effectively no runtime control flow here; the translation unit exists to compile under specific target options and satisfy final scan directives.

## Dependencies
Headers: `builtins-1.fold.h`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power8 -O2" } */`.

## Integration Points
Shared local helpers are pulled in through `builtins-1.fold.h`.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc64le-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power8 -O2" } */`
