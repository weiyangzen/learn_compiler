# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/harden-cfr-tail-ub.c

## Purpose
This file validates `-fharden-control-flow-redundancy` instrumentation behavior for `harden-cfr-tail-ub.c`. It checks where GCC inserts inline or out-of-line checks around returns, tail calls, or noreturn-like edges.

## Important APIs/Data Structures
Important APIs are the small test functions `f1`, `f2`, `f3` and the hard-CFR dump produced by `-fdump-tree-hardcfr`. There are no complex data structures; the value is in edge shape. Functions: `f1`, `f2`, `f3`. Builtin surface: `__builtin_trap`.

## Control Flow
Control flow constructs the exact return shapes of interest, such as falling off non-void functions or tail-call-like returns, then relies on dump scans to count inserted check calls and trap sites.

## Dependencies
This translation unit is mostly self-contained and depends on GCC builtin handling plus the standard headers it includes.

## Integration Points
Integration points are the hard-CFR middle-end pass, return-path analysis, exception handling options, and DejaGnu dump scanners that make instrumentation placement observable. Relevant DejaGnu hooks include `dg-do compile `, `dg-options "-fharden-control-flow-redundancy -fhardcfr-check-returning-calls -fno-hardcfr-check-exceptions -fdump-tree-hardcfr -ffat-lto-objects -Wno-return-type" `.

## Risks
Risks include missing checks on unusual returning calls, double instrumentation, and behavior changes when control-flow hardening interacts with tail-call optimization.

## Test/Build Signals
This file is exercised in `compile` mode. Signals are compile-time dump assertions only: the file succeeds when the hard-CFR dump contains the expected number of checks, traps, and insertion-site diagnostics.
