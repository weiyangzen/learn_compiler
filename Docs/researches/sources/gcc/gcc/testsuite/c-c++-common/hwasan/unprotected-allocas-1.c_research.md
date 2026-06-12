# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/unprotected-allocas-1.c

## Purpose
This HWAddressSanitizer-focused test exercises compiler instrumentation or runtime interface behavior in `unprotected-allocas-1.c`, using a small C/C++ fragment to confirm GCC emits compatible HWASan code, diagnostics, or runtime outcomes.

## Important APIs/Data Structures
- The file is intentionally minimal; its main “API” surface is the testsuite directive block and the exact source syntax GCC is expected to accept or reject.

## Control Flow
The file relies mainly on top-level declarations and preprocessor checks rather than a multi-function program structure.

## Dependencies
- Direct includes: `"unprotected-allocas-0.c"`.
- Target/runtime prerequisites from `dg-require-effective-target`: `hwaddress_exec`.
- Compilation flags pinned by the test: `--param hwasan-instrument-allocas=0 -save-temps`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Post-build inspection hooks scan generated artifacts using directives such as `scan-assembler-not`.
- Quoted includes tie this file to adjacent fixture headers or translation-unit fragments, so directory layout and include order are part of the test contract.

## Risks
- Target gating matters; different back ends, ABIs, or runtime libraries may expose unsupported features or slightly different behavior from the configuration this test assumes.
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.
- Code-generation scans can fail due to harmless assembly formatting or pass-pipeline changes, not just semantic regressions.

## Test/Build Signals
- Primary harness action: `run`.
- Pinned build flags: `--param hwasan-instrument-allocas=0 -save-temps`.
- Effective-target checks gate execution/compilation on: `hwaddress_exec`.
- Artifact validation uses scan directives: `scan-assembler-not`.
