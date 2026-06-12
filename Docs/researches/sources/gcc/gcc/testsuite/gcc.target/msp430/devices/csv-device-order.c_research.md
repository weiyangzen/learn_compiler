# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/devices/csv-device-order.c

## Purpose
Test that MCU names in devices.csv are only chosen if the full device name is matched exactly. msp430f0123 (with 430X ISA and f5series hwmult) appears before msp430f012 in devices.csv, but should not be matched. Errors and warnings will be emitted if msp430f0123 is wrongly matched. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
There is no meaningful reusable API surface here beyond the translation-unit layout, target options, and testsuite directives.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Local includes: `devices-main.c` (also part of this assigned subset). Option-sensitive behavior is driven by `{ dg-additional-options "-mmcu=msp430f012 -mcpu=msp430 -mhwmult=16bit" }`. Execution coverage is gated by `{ dg-skip-if "MCU supports 430 ISA only" { *-*-* } { "-mlarge" "-mcpu=msp430x*" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for device database selection and MCU option parsing. It also follows the testsuite pattern of reusing helper translation units by textual inclusion while changing only local options or expected outputs.

## Risks
Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-mmcu=msp430f012 -mcpu=msp430 -mhwmult=16bit" }. Guards: { dg-skip-if "MCU supports 430 ISA only" { *-*-* } { "-mlarge" "-mcpu=msp430x*" } { "" } }.
