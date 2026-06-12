# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/armv8-r.c

## Purpose
This file is a feature-macro sanity check. It compiles under a specific architecture/extension selection and fails intentionally if the corresponding ACLE preprocessor macro is missing or wrong.

## Important APIs/Data Structures
The file keeps its API surface deliberately small so the test signal stays attributable to one compiler behavior.

## Control Flow
There is almost no runtime flow. The key branch is preprocessor-time: compilation should stop with `#error` if the requested ACLE feature macro is absent under the selected target options.

## Dependencies
Dependencies are intentionally narrow; most tests rely only on the compiler, the DejaGnu harness, and any explicitly included target headers.

## Integration Points
Integration is through target headers, target options, and assembler/body scanning. The source usually exists only to make one intrinsic or sysreg path visible to the backend matcher. Observed harness directives include dg-do compile , dg-options "-march=armv8-r" .

## Risks
Assembly regexes and body matchers are intentionally strict, so benign scheduling or mnemonic-selection changes can break the test even when semantics remain correct.

## Test/Build Signals
Primary harness action: dg-do compile . Notable build options: dg-options "-march=armv8-r" .
