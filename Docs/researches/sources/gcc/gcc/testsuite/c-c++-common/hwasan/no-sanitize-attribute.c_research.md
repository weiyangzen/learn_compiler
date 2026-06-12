# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/no-sanitize-attribute.c

## Purpose
This HWAddressSanitizer-focused test exercises compiler instrumentation or runtime interface behavior in `no-sanitize-attribute.c`, using a small C/C++ fragment to confirm GCC emits compatible HWASan code, diagnostics, or runtime outcomes.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `__attribute__`, `f`.

## Control Flow
The source is split across 2 functions (__attribute__, f), each modeling a separate test case or helper path.

## Dependencies
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Post-build inspection hooks scan generated artifacts using directives such as `scan-assembler-times`.

## Risks
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.
- Code-generation scans can fail due to harmless assembly formatting or pass-pipeline changes, not just semantic regressions.

## Test/Build Signals
- Primary harness action: `compile`.
- Artifact validation uses scan directives: `scan-assembler-times`.
