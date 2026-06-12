# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-gnb-2.c

## Purpose
This file exercises `vec_gnb`, a Power10 builtin that gathers every Nth bit from a `vector unsigned __int128` into an `unsigned long long` result. The suite covers normal execution, assembler presence, and diagnostic enforcement for invalid literal strides.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_gnb`.
- Top-level entry points: `do_vec_gnb`, `main`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include `do_vec_gnb`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target int128 } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-require-effective-target int128 } */`
- `/* { dg-options "-mdejagnu-cpu=power10" } */`
- `return vec_gnb (source, 0);	/* { dg-error "between 2 and 7" } */`
- `return vec_gnb (source, -1);	/* { dg-error "between 2 and 7" } */`
- `return vec_gnb (source, 8);	/* { dg-error "between 2 and 7" } */`
- `return vec_gnb (source, 1);	/* { dg-error "between 2 and 7" } */`
- `return vec_gnb (source, stride);	/* { dg-error "literal" } */`
