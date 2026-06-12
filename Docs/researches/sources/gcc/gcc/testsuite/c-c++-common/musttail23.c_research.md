# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail23.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail23.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `foo`.

## Control Flow
The file is organized around `foo`, which contains the entire test scenario. Conditional branches appear 13 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 14 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-W -Wall`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `empty declaration`, `attributes at the beginning of statement are ignored`, `'musttail' attribute does not take any arguments`, `expected`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Primary harness action: `compile`.
- Pinned build flags: `-W -Wall`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
