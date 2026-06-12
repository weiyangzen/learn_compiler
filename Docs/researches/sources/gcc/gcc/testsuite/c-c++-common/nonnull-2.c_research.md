# Research: sources/gcc/gcc/testsuite/c-c++-common/nonnull-2.c

## Purpose
This attribute diagnostics test uses `nonnull-2.c` to verify that GCC warns correctly when parameters declared `nonnull` are compared against null or otherwise used inconsistently with their contract.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `foo`.
- Global state/declarations that carry the test condition: `char **p = &cp3`.

## Control Flow
The file is organized around `foo`, which contains the entire test scenario. Conditional branches appear 4 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 5 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-Wnonnull-compare`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `'nonnull' argument`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Primary harness action: `compile`.
- Pinned build flags: `-Wnonnull-compare`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
