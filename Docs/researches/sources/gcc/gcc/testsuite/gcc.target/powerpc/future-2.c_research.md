# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/future-2.c

## Purpose
This is a target-feature smoke test. It verifies that GCC accepts future CPU names and propagates the expected predefined macro or per-function target attribute.

## Important APIs/Data Structures
`__attribute__`, `__attribute__ annotations`, `foo_p9`, `foo_p10`, `foo_p11`, `foo_future`

## Control Flow
The test is organized as small one-purpose entry points (`foo_p9`, `foo_p10`, `foo_p11`, `foo_future`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Build options: `/* { dg-options "-O2" } */`.

## Integration Points
Per-function target selection is part of the integration contract here, so the test covers the bridge between front-end attributes/pragmas and PowerPC backend option state.

## Risks
The main risk is silent drift between the source pattern and the exact backend optimization the file was written to pin down.

## Test/Build Signals
Mode: `/* { dg-do compile } */`.
