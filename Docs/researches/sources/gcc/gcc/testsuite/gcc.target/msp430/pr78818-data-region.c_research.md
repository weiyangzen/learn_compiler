# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/pr78818-data-region.c

## Purpose
This MSP430 testsuite file targets memory region and section-attribute handling. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Representative backend artifacts include `.either.data`, `.either.bss`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Local includes: `pr78818-real.c` (also part of this assigned subset). Option-sensitive behavior is driven by `{ dg-options "-mlarge -mdata-region=either" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for memory region and section-attribute handling. Success is judged through assembler-visible patterns such as `.either.data`, `.either.bss` rather than through a complex user-facing API. It also follows the testsuite pattern of reusing helper translation units by textual inclusion while changing only local options or expected outputs.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mlarge -mdata-region=either" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430" } { "" } }. Final checks: `{ dg-final { scan-assembler-not "\\.either\\.data" } }`, `{ dg-final { scan-assembler-not "\\.either\\.bss" } }`.
