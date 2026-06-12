# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail20.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail20.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `cstruct`.
- User-defined types and data shapes: `struct str`.
- Global state/declarations that carry the test condition: `int a, b`.

## Control Flow
The file is organized around `cstruct`, which contains the entire test scenario. Conditional branches appear 1 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 2 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-fdelayed-branch`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `'musttail' attribute ignored`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Primary harness action: `compile { target struct_musttail`.
- Pinned build flags: `-fdelayed-branch`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
