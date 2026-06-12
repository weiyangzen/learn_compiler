# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/tiny-printf.c

## Purpose
This MSP430 testsuite file targets target backend code generation. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
There is no meaningful reusable API surface here beyond the translation-unit layout, target options, and testsuite directives.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mtiny-printf" }`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mtiny-printf" }. Expected diagnostics: `{ dg-error "GCC must be configured with --enable-newlib-nano-formatted-io to use -mtiny-printf" "" { target { ! newlib_nano_io } } 0 }`.
