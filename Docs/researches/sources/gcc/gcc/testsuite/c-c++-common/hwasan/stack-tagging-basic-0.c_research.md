# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/stack-tagging-basic-0.c

## Purpose
This HWAddressSanitizer-focused test exercises compiler instrumentation or runtime interface behavior in `stack-tagging-basic-0.c`, using a small C/C++ fragment to confirm GCC emits compatible HWASan code, diagnostics, or runtime outcomes.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `accessing_pointers`, `using_stack`, `main`.
- Preprocessor helpers: `ARG`.
- Global state/declarations that carry the test condition: `int x = right[2]`, `int big_array[10]`, `int other_array[20]`, `int global`.

## Control Flow
The source is split across 3 functions (accessing_pointers, using_stack, main), each modeling a separate test case or helper path.

## Dependencies
- Target/runtime prerequisites from `dg-require-effective-target`: `hwaddress_exec`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- Target gating matters; different back ends, ABIs, or runtime libraries may expose unsupported features or slightly different behavior from the configuration this test assumes.
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.

## Test/Build Signals
- Primary harness action: `run`.
- Effective-target checks gate execution/compilation on: `hwaddress_exec`.
