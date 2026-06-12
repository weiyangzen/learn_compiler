# Research: sources/gcc/gcc/testsuite/gcc.target/i386/pr113729-adc-sbb.c

## Purpose
This file is a GCC testsuite C testcase for `pr113729-adc-sbb.c` under `gcc.target/i386`. It runs as a `compile { target { ! ia32 } }` testcase through DejaGnu and keeps the expected x86 behavior close to the source with inline directives. It preserves a narrow backend regression by checking final assembly or dump artifacts rather than runtime behavior, which is typical for `gcc.target/i386` code-generation tests. Scenario-shaping options include -mapx-features=ndd -march=x86-64 -O2.

## Important APIs/data structures
- Macro definitions used as fixtures: FC, FC0.
- GCC attributes under test: noipa.

## Control flow
There is little callable surface; the file mainly triggers parser, diagnostic, or code-generation checks through declarations and directives. Visible statement structure includes 2 `return`. Post-compile validation is driven by artifact scans such as movz. Most files are compile-only probes where the interesting flow is GCC's lowering of the source pattern into i386-specific assembly or diagnostics.

## Dependencies
Attribute parsing and propagation matter via noipa. Compiler-pass and backend dependencies are selected with options such as -mapx-features=ndd -march=x86-64 -O2. The file is otherwise self-contained and depends mainly on GCC's i386 backend plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile { target { ! ia32 } }. `dg-options` contributes -mapx-features=ndd -march=x86-64 -O2. `dg-warning` contributes comparison between pointer and integer. `dg-final` appears 1 time(s) to gate execution or validate the final compiler artifact. Artifact integration is expressed through scan patterns such as movz. The path `sources/gcc/gcc/testsuite/gcc.target/i386/pr113729-adc-sbb.c` is integrated through the `gcc.target/i386` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, emission point, or caret placement changes can fail the testcase without a semantic regression. Pattern scans over assembly or dumps are brittle when pass naming, instruction spelling, or formatting changes. Attribute semantics are central, so parser or propagation refactors can invalidate expectations. The main risk is narrow regression drift in the exact historical x86 behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 63 source lines, 2135 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-warning` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage.
