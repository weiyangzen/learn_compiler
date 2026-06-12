# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-stril-20.c

## Purpose
This family tests `vec_stril`, the Power10 string-isolate-left builtin, for unsigned/signed byte and halfword vectors. Depending on the specific file it either checks runtime semantics, verifies direct instruction selection, or confirms that `vec_stril` and `vec_stril_p` can fuse into dot-form instructions during recursive control-flow optimization.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_stril`, `vec_stril_p`, `vec_all_eq`.
- Top-level entry points: `doString`.

## Control Flow
The compile-only forms are either single-call wrappers around the builtin or tiny recursive `doString` helpers that combine the value and predicate builtins. They exist to force GCC to choose the correct dot-form instruction count at `-O1` versus `-O2`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target power10_ok } */`.
- Target/compiler options: `/* { dg-options "-O1 -mdejagnu-cpu=power10" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run { target { power10_hw } } } */`
- `/* { dg-do link { target { ! power10_hw } } } */`
- `/* { dg-require-effective-target power10_ok } */`
- `/* { dg-options "-O1 -mdejagnu-cpu=power10" } */`
