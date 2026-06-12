# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/devices/csv-using-installed.c

## Purpose
This tests that devices.csv can be installed into the "$TOOLCHAIN_ROOT/msp430-elf/include/devices/" and used to read device data. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
There is no meaningful reusable API surface here beyond the translation-unit layout, target options, and testsuite directives.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Local includes: `devices-main.c` (also part of this assigned subset). Option-sensitive behavior is driven by `{ dg-additional-options "-mmcu=msp430_28" }`.

## Integration Points
The file plugs directly into the MSP430 backend path for device database selection and MCU option parsing. Success is judged through diagnostic matching rather than through a complex user-facing API. It also follows the testsuite pattern of reusing helper translation units by textual inclusion while changing only local options or expected outputs.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-mmcu=msp430_28" }. Expected diagnostics: `{ dg-warning "supports 430X ISA but '-mcpu' option is set to 430" "" { target msp430_430_selected } 0 }`, `{ dg-warning "supports f5series hardware multiply" "" { target msp430_hwmul_not_f5 } 0 }`.
