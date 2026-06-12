# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/data-attributes.c

## Purpose
This test checks that persistent and noinit data are handled correctly. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. File-scope state under observation: `int a`; `int b = 0`; `int c = 1`. Attributes explicitly exercised include `noreturn`, `noinit`, `persistent`.

## Control Flow
`main` performs narrow validation and aborts immediately when code generation or runtime behavior diverges.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O2" }`.

## Integration Points
The file plugs directly into the MSP430 backend path for memory region and section-attribute handling.

## Risks
The test is narrow by design and may not detect regressions outside the specific backend decision point it exercises.

## Test/Build Signals
Mode: { dg-do run }. Options: { dg-options "-O2" }.
