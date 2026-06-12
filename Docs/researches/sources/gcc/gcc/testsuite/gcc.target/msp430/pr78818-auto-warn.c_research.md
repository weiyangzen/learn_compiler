# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/pr78818-auto-warn.c

## Purpose
This MSP430 testsuite file targets memory region and section-attribute handling. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Attributes explicitly exercised include `persistent`.

## Control Flow
`main` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Dependencies are minimal: the file mainly relies on the target backend, DejaGNU harness behavior, and compiler-provided builtins or predefined macros.

## Integration Points
The file plugs directly into the MSP430 backend path for memory region and section-attribute handling. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks.

## Test/Build Signals
Mode: { dg-do compile }. Expected diagnostics: `__attribute__((persistent)) int persistent_1 = 1; /* { dg-error "'persistent' attribute cannot be specified for local variables" }`, `__attribute__((persistent)) int persistent_2 = 0; /* { dg-error "'persistent' attribute cannot be specified for local variables" }`.
