# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/mcpu-is-430xv2.c

## Purpose
Verify that the alternate way of selecting the 430XV2 ISA (i.e. with the value "430XV2" instead of "msp430xv2") successfully selects the correct ISA. 430xv2 doesn't actually have any observable effect on codegen, so we have to just test for 430X. There is no runtime body; success depends on the selected target macros and option mapping.

## Important APIs/Data Structures
There is no meaningful reusable API surface here beyond the translation-unit layout, target options, and testsuite directives.

## Control Flow
There is no executable control flow. Preprocessor checks either accept the selected target macros or deliberately fail the compile.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mcpu=430XV2" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=*" "-mmcu=*" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation.

## Risks
Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mcpu=430XV2" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=*" "-mmcu=*" } { "" } }.
