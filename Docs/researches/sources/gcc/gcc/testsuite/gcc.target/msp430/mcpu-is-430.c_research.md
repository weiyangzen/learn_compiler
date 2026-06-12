# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/mcpu-is-430.c

## Purpose
Verify that the alternate way of selecting the 430 ISA (i.e. with the value "430" instead of "msp430") successfully selects the correct ISA. There is no runtime body; success depends on the selected target macros and option mapping.

## Important APIs/Data Structures
There is no meaningful reusable API surface here beyond the translation-unit layout, target options, and testsuite directives.

## Control Flow
There is no executable control flow. Preprocessor checks either accept the selected target macros or deliberately fail the compile.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mcpu=430" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=*" "-mmcu=*" "-mlarge" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation.

## Risks
Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mcpu=430" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=*" "-mmcu=*" "-mlarge" } { "" } }.
