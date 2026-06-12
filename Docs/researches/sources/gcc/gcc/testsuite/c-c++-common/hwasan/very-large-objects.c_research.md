# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/very-large-objects.c

## Purpose
This HWAddressSanitizer-focused test exercises compiler instrumentation or runtime interface behavior in `very-large-objects.c`, using a small C/C++ fragment to confirm GCC emits compatible HWASan code, diagnostics, or runtime outcomes.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `foo`, `bar`, `baz`, `very_large_offset`.
- User-defined types and data shapes: `uint64_t`.
- Global state/declarations that carry the test condition: `char s[ASIZE]`.
- External interfaces the file depends on: `abort`.

## Control Flow
The source is split across 4 functions (foo, bar, baz, very_large_offset), each modeling a separate test case or helper path. Conditional branches appear 4 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape.

## Dependencies
- Link-time or runtime symbols expected from elsewhere: `abort`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.

## Test/Build Signals
- Primary harness action: `compile`.
