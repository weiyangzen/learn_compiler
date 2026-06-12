# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/object-attributes-mlarge.c

## Purpose
This MSP430 testsuite file targets target backend code generation. Its harness is anchored by `main`.

## Important APIs/Data Structures
Defined functions: `main`. Representative backend artifacts include `.mspabi_attribute 4, 2`, `.mspabi_attribute 6, 2`, `.mspabi_attribute 8, 2`, `.gnu_attribute 4, 1`.

## Control Flow
`main` is an infinite-loop stub used only so object attributes or predefines can be inspected in a valid translation unit.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mlarge" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation. Success is judged through assembler-visible patterns such as `.mspabi_attribute 4, 2`, `.mspabi_attribute 6, 2`, `.mspabi_attribute 8, 2` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mlarge" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430" } { "" } }. Final checks: `{ dg-final { scan-assembler ".mspabi_attribute 4, 2" } }`, `{ dg-final { scan-assembler ".mspabi_attribute 6, 2" } }`, `{ dg-final { scan-assembler ".mspabi_attribute 8, 2" } }`, `{ dg-final { scan-assembler ".gnu_attribute 4, 1" { target msp430_region_lower } } }`, `{ dg-final { scan-assembler ".gnu_attribute 4, 2" { target { ! msp430_region_lower } } } }`.
