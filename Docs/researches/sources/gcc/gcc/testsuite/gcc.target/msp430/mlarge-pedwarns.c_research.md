# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/mlarge-pedwarns.c

## Purpose
Ensure the use of builtin macros that contain __int20__ in their expansion don't cause ISO C errors when -pedantic-errors is passed. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
File-scope state under observation: `__SIZE_TYPE__ a`; `__INTPTR_TYPE__ b`; `__UINTPTR_TYPE__ c`; `__PTRDIFF_TYPE__ d`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mlarge -pedantic-errors" }`. Execution coverage is gated by `{ dg-skip-if "" { "*-*-*" } { "-mcpu=msp430" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation.

## Risks
Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mlarge -pedantic-errors" }. Guards: { dg-skip-if "" { "*-*-*" } { "-mcpu=msp430" } { "" } }.
