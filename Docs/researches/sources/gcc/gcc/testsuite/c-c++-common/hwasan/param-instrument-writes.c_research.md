# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/param-instrument-writes.c

## Purpose
This HWAddressSanitizer-focused test exercises compiler instrumentation or runtime interface behavior in `param-instrument-writes.c`, using a small C/C++ fragment to confirm GCC emits compatible HWASan code, diagnostics, or runtime outcomes.

## Important APIs/Data Structures
- The file is intentionally minimal; its main “API” surface is the testsuite directive block and the exact source syntax GCC is expected to accept or reject.

## Control Flow
The file relies mainly on top-level declarations and preprocessor checks rather than a multi-function program structure.

## Dependencies
- Direct includes: `"param-instrument-reads.c"`.
- Compilation flags pinned by the test: `--param hwasan-instrument-reads=0 --param hwasan-instrument-writes=0`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Post-build inspection hooks scan generated artifacts using directives such as `scan-assembler-not`.
- Quoted includes tie this file to adjacent fixture headers or translation-unit fragments, so directory layout and include order are part of the test contract.

## Risks
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.
- Code-generation scans can fail due to harmless assembly formatting or pass-pipeline changes, not just semantic regressions.

## Test/Build Signals
- Primary harness action: `compile`.
- Pinned build flags: `--param hwasan-instrument-reads=0 --param hwasan-instrument-writes=0`.
- Artifact validation uses scan directives: `scan-assembler-not`.
