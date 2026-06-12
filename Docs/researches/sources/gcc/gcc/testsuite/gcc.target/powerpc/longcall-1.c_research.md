# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/longcall-1.c

## Purpose
This file checks long-call handling. One variant verifies the `__longcall__` attribute during PIC compilation, while the runnable variant ensures `-mlongcall` does not break ordinary code generation or nested-function references.

## Important APIs/Data Structures
`__attribute__`, `__attribute__ annotations`, `bar`

## Control Flow
The test is organized as small one-purpose entry points (`bar`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Build options: `/* { dg-options "-fpic" } */`.

## Integration Points
Its primary integration point is the DejaGnu PowerPC target harness, which compiles the file with the encoded options and inspects the resulting artifacts.

## Risks
The main risk is silent drift between the source pattern and the exact backend optimization the file was written to pin down.

## Test/Build Signals
Mode: `/* { dg-do compile { target fpic } } */`.
