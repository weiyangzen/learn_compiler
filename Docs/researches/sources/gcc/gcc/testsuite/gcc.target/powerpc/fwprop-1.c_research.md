# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fwprop-1.c

## Purpose
This is an RTL-pass regression test for forward propagation. It uses volatile inline asm to ensure the pass does not propagate values through an operand that must remain opaque.

## Important APIs/Data Structures
`volatile inline asm`, `DejaGnu RTL dump scanning`, `foo`

## Control Flow
The test is organized as small one-purpose entry points (`foo`). Each function builds one vector or scalar pattern, returns it or stores it, and leaves overall validation to the DejaGnu assembler scans attached at the end of the file.

## Dependencies
Build options: `/* { dg-options "-O1 -fdump-rtl-fwprop1-details" } */`.

## Integration Points
DejaGnu `scan-assembler` or dump checks are the final integration hook: the test only passes when the emitted assembly or RTL dump still matches the encoded backend expectation.

## Risks
The main risk is silent drift between the source pattern and the exact backend optimization the file was written to pin down.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Post-build checks: `/* { dg-final { scan-rtl-dump-not "propagating insn" "fwprop1" } } */`.
