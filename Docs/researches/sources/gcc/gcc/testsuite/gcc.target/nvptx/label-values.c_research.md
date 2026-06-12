# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/label-values.c

## Purpose
This NVPTX testsuite file targets target backend code generation. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`.

## Control Flow
`main` uses direct labels and gotos so target support or diagnostics are exercised explicitly.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for target backend code generation. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic" }. Expected diagnostics: `void *ptr = &&L1; /* { dg-message "sorry, unimplemented: target cannot support label values" "" }`.
