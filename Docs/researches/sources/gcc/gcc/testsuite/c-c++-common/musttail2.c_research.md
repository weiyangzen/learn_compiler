# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail2.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail2.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `test_2_callee`, `test_2_caller`, `test_3`, `test_6`.
- User-defined types and data shapes: `struct box`.
- Global state/declarations that carry the test condition: `struct box b`.
- External interfaces the file depends on: `setjmp`, `f7`.

## Control Flow
The source is split across 4 functions (test_2_callee, test_2_caller, test_3, test_6), each modeling a separate test case or helper path. Conditional branches appear 1 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 5 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Link-time or runtime symbols expected from elsewhere: `setjmp`, `f7`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `cannot tail-call: `.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Primary harness action: `compile { target { musttail && { c || c++11`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
