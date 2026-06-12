# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-stril-8.c

## Purpose
This family tests `vec_stril`, the Power10 string-isolate-left builtin, for unsigned/signed byte and halfword vectors. Depending on the specific file it either checks runtime semantics, verifies direct instruction selection, or confirms that `vec_stril` and `vec_stril_p` can fuse into dot-form instructions during recursive control-flow optimization.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_stril`, `vec_stril_p`.
- Top-level entry points: `doString`.

## Control Flow
The compile-only forms are either single-call wrappers around the builtin or tiny recursive `doString` helpers that combine the value and predicate builtins. They exist to force GCC to choose the correct dot-form instruction count at `-O1` versus `-O2`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Target/compiler options: `/* { dg-options "-O1 -mdejagnu-cpu=power10 -O1" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Compile-only tests are brittle to backend refactoring because they usually assert exact mnemonics, instruction counts, or dump artifacts rather than semantic equivalence.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-O1 -mdejagnu-cpu=power10 -O1" } */`
- `/* { dg-final { scan-assembler-times {\mvstribl\.} 1 { target { be } } } } */`
- `/* { dg-final { scan-assembler-times {\mvstribl\M[^.]} 0 { target { be } } } } */`
- `/* { dg-final { scan-assembler-times {\mvstribr} 0 { target { be } } } } */`
- `/* { dg-final { scan-assembler-times {\mvstribr\.} 1 { target { le } } } } */`
- `/* { dg-final { scan-assembler-times {\mvstribr\M[^.]} 0 { target { le } } } } */`
- `/* { dg-final { scan-assembler-times {\mvstribl} 0 { target { le } } } } */`
