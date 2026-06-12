# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail5.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail5.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `foo`, `foo2`, `foo3`.
- Global state/declarations that carry the test condition: `int i`.

## Control Flow
The source is split across 3 functions (foo, foo2, foo3), each modeling a separate test case or helper path. Conditional branches appear 2 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 3 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-std=c23`, `-std=gnu++11`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `attribute`, `\(before numeric constant|attribute\)`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Primary harness action: `compile`.
- Pinned build flags: `-std=c23`, `-std=gnu++11`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
