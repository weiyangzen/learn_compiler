# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail29.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail29.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `baz`, `qux`, `corge`.
- User-defined types and data shapes: `struct S`, `struct T`.
- Global state/declarations that carry the test condition: `int a = 42`, `struct T b`.

## Control Flow
The source is split across 3 functions (baz, qux, corge), each modeling a separate test case or helper path. Conditional branches appear 15 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 17 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-O2 -Wmusttail-local-addr`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `address of parameter 'x' passed to 'musttail' call argument`, `address of label passed to 'musttail' call argument`, `address of automatic variable 'a' passed to 'musttail' call ...`, `address of automatic variable 'b' passed to 'musttail' call ...`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Primary harness action: `compile { target { musttail && { c || c++11`.
- Pinned build flags: `-O2 -Wmusttail-local-addr`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
