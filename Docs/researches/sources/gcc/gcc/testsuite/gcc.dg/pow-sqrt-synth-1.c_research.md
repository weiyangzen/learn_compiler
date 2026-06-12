# Research: sources/gcc/gcc/testsuite/gcc.dg/pow-sqrt-synth-1.c

## Purpose
- This file is a wrapper test for GCC's `pow`/`sqrt` simplification logic under aggressive math optimization. Its purpose is to set options and macro parameters, then delegate the actual runtime or compile-time checks to the shared included test body.

## Important APIs/Data Structures
- The `pow`/`sqrt` simplification family is driven by test parameters and a shared include file, with this wrapper file selecting optimization depth and exponent constants.
- Preprocessor macros such as `EXPN` are part of the data contract passed into the shared test body.

## Control Flow
- Control enters through the shared included test body rather than this wrapper file's own functions.
- This wrapper configures the math optimization environment first, then relies on the included code to execute the actual runtime assertions or folding checks.

## Dependencies
- The file is mostly self-contained and relies on GCC builtins, standard syntax, or forward declarations rather than large local includes.
- Several behaviors also rely on GCC-specific language extensions or builtins present in the source itself.

## Integration Points
- The file integrates with the testsuite harness through its DejaGnu directives and, where present, dump scans or runtime assertions that validate a specific compiler stage.
- Dump-scan directives create a direct integration point with a named compiler dump file, tying the testcase to a specific optimization representation.

## Risks
- Fast-math simplification tests depend on target floating-point properties and optimization heuristics, so changes in folding depth or math-mode handling can affect them even without user-visible regressions elsewhere.

## Test/Build Signals
- Compilation mode is declared inline via `/* { dg-do compile { target sqrt_insn } } */`.
- Driver options are part of the test contract via `/* { dg-options "-fdump-tree-pow -Ofast --param max-pow-sqrt-depth=8" } */`.
- Driver options are part of the test contract via `/* { dg-additional-options "-mfloat-abi=softfp -mfpu=neon-vfpv4" { target arm*-*-* } } */`.
- The test validates compiler output in a final scan directive: `/* { dg-final { scan-tree-dump-times "synthesizing" 7 "pow" } } */`.
- At least one final scan directive makes compiler output inspection, rather than execution, the decisive success signal.
