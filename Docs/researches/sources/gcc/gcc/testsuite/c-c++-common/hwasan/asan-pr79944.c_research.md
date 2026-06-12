# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/asan-pr79944.c

## Purpose
This HWAddressSanitizer-focused test exercises compiler instrumentation or runtime interface behavior in `asan-pr79944.c`, using a small C/C++ fragment to confirm GCC emits compatible HWASan code, diagnostics, or runtime outcomes.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `main`.
- User-defined types and data shapes: `struct S`.
- Compiler builtins visible in the source: `__builtin_malloc`, `__builtin_offsetof`, `__builtin_abort`, `__builtin_free`.

## Control Flow
The file is organized around `main`, which contains the entire test scenario. Conditional branches appear 1 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. Runtime validation funnels mismatches into `__builtin_abort`, making the control-flow endpoint a binary pass/fail signal.

## Dependencies
- Target/runtime prerequisites from `dg-require-effective-target`: `hwaddress_exec`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- Target gating matters; different back ends, ABIs, or runtime libraries may expose unsupported features or slightly different behavior from the configuration this test assumes.
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.
- Where the test self-checks with `__builtin_abort`, any missed corner case usually appears only as a generic abort, so triage depends on reproducing the exact compiled configuration.

## Test/Build Signals
- Primary harness action: `run`.
- Effective-target checks gate execution/compilation on: `hwaddress_exec`.
