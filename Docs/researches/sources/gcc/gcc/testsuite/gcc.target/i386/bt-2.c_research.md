# Research: sources/gcc/gcc/testsuite/gcc.target/i386/bt-2.c

## Purpose
This file is a compile-only GCC i386 testsuite case that exercises PR regression test for target/36473. Its main success criterion is that the emitted assembly or dump output matches the embedded DejaGnu expectations.

## Important APIs/Data Structures
Functions defined here: `test`.

## Control Flow
The file flows through `test`. For compile-only cases, the C body exists mainly to steer GCC toward a particular lowering; the harness then inspects assembler or dump output rather than executing the code.

## Dependencies
Key compiler flags come from DejaGnu options such as `"-O2 -mtune=core2"`.

## Integration Points
It integrates with the GCC DejaGnu testsuite through in-source `dg-*` directives that specify how the file should be compiled, run, and validated. The backend-facing integration point is the expected mnemonic or dump pattern embedded in the final scan directives, which couple this test directly to GCC output formatting and instruction selection.

## Risks
The main brittleness is output coupling: small backend scheduling, register-allocation, or pretty-print changes can break the regex checks without changing semantics.

## Test/Build Signals
Mode: `compile`. Build flags: `"-O2 -mtune=core2"`. Final validation hooks include `{ scan-assembler "btl\[ \t\]" { target { ! lp64` and `{ scan-assembler "btq\[ \t\]" { target lp64`.
