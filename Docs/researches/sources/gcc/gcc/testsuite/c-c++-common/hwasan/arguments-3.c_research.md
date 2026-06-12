# Research: sources/gcc/gcc/testsuite/c-c++-common/hwasan/arguments-3.c

## Purpose
This HWAddressSanitizer-focused test exercises compiler instrumentation or runtime interface behavior in `arguments-3.c`, using a small C/C++ fragment to confirm GCC emits compatible HWASan code, diagnostics, or runtime outcomes.

## Important APIs/Data Structures
- The file is intentionally minimal; its main “API” surface is the testsuite directive block and the exact source syntax GCC is expected to accept or reject.

## Control Flow
The file relies mainly on top-level declarations and preprocessor checks rather than a multi-function program structure.

## Dependencies
- Compilation flags pinned by the test: `-fsanitize=thread,address`.
- The file depends on HWASan instrumentation support and, for run tests, a runtime that emits the expected tagged-memory diagnostics.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `'-fsanitize=thread' is incompatible with '-fsanitize=address...`, `'-fsanitize=thread' is incompatible with '-fsanitize=hwaddre...`, `'-fsanitize=hwaddress' is incompatible with '-fsanitize=addr...`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.
- Sanitizer tests are sensitive to runtime configuration, stack layout, pointer tagging details, and optimization level, so nondeterminism or platform-specific report differences are the main risk.

## Test/Build Signals
- Primary harness action: `compile`.
- Pinned build flags: `-fsanitize=thread,address`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
