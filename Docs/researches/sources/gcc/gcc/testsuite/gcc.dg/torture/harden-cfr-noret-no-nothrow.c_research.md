# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/harden-cfr-noret-no-nothrow.c

## Purpose
This file validates `-fharden-control-flow-redundancy` instrumentation behavior for `harden-cfr-noret-no-nothrow.c`. It checks where GCC inserts inline or out-of-line checks around returns, tail calls, or noreturn-like edges.

## Important APIs/Data Structures
Important APIs are the small test functions none beyond the translation unit itself and the hard-CFR dump produced by `-fdump-tree-hardcfr`. There are no complex data structures; the value is in edge shape. Macros: `ATTR_NOTHROW_OPT`. Builtin surface: `__builtin_trap`.

## Control Flow
Control flow constructs the exact return shapes of interest, such as falling off non-void functions or tail-call-like returns, then relies on dump scans to count inserted check calls and trap sites.

## Dependencies
Direct includes: `../../c-c++-common/torture/harden-cfr-noret.c`. Local test helpers: `../../c-c++-common/torture/harden-cfr-noret.c`.

## Integration Points
Integration points are the hard-CFR middle-end pass, return-path analysis, exception handling options, and DejaGnu dump scanners that make instrumentation placement observable. Relevant DejaGnu hooks include `dg-do compile `, `dg-options "-fharden-control-flow-redundancy -fhardcfr-check-noreturn-calls=nothrow -fdump-tree-hardcfr -ffat-lto-objects" `.

## Risks
Risks include missing checks on unusual returning calls, double instrumentation, and behavior changes when control-flow hardening interacts with tail-call optimization.

## Test/Build Signals
This file is exercised in `compile` mode. Signals are compile-time dump assertions only: the file succeeds when the hard-CFR dump contains the expected number of checks, traps, and insertion-site diagnostics.
