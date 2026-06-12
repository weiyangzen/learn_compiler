# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-rotate-4.c

## Purpose
This compile-only vectorizer test checks whether scalar rotate idioms on arrays are recognized and mapped to Power vector rotate instructions. Different files cover Altivec byte/halfword/word rotates versus Power8 doubleword rotates, and constant versus variable rotate counts.

## Important APIs/Data Structures
- Top-level entry points: `testULL`.
- Macro/configuration surface: `N=256`.

## Control Flow
The file is compile-only: each top-level function exists to force GCC to lower one recognizable idiom into target-specific instructions. The interesting control flow is therefore the sequence of independent helper functions (`testULL`), not a runtime `main`.

## Dependencies
- Target/compiler options: `/* { dg-options "-O3 -mdejagnu-cpu=power8" } */`.

## Integration Points
The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures.

## Test/Build Signals
- `/* { dg-options "-O3 -mdejagnu-cpu=power8" } */`
- `/* { dg-final { scan-assembler {\mvrld\M} } } */`
