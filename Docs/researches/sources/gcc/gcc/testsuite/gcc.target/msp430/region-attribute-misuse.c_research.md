# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/region-attribute-misuse.c

## Purpose
This MSP430 testsuite file targets memory region and section-attribute handling. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Attributes explicitly exercised include `upper`, `lower`, `either`, `section(".upper.data"`, `section(".lower.data"`, `section(".either.data"`. Representative backend artifacts include `.section.*upper.data`, `.section.*lower.data`, `.section.*either.data`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430" "-mlarge" "-mcode-region=*" "-mdata-region=*" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for memory region and section-attribute handling. Success is judged through assembler-visible patterns such as `.section.*upper.data`, `.section.*lower.data`, `.section.*either.data`, diagnostic matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Negative tests are sensitive to exact diagnostic wording and parser range checks. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430" "-mlarge" "-mcode-region=*" "-mdata-region=*" } { "" } }. Final checks: `{ dg-final { scan-assembler ".section.*upper.data" } }`, `{ dg-final { scan-assembler ".section.*lower.data" } }`, `{ dg-final { scan-assembler ".section.*either.data" } }`. Expected diagnostics: `int __attribute__((upper)) upper_bss; /* { dg-warning "'upper' attribute ignored. Large memory model .'-mlarge'. is required" }`, `int __attribute__((lower)) lower_bss; /* { dg-warning "'lower' attribute ignored. Large memory model .'-mlarge'. is required" }`, `int __attribute__((either)) either_bss; /* { dg-warning "'either' attribute ignored. Large memory model .'-mlarge'. is required" }`.
