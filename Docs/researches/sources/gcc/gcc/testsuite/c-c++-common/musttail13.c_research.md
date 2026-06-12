# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail13.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail13.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `f`.

## Control Flow
The file is organized around `f`, which contains the entire test scenario. The test uses 2 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- The source is largely self-contained and depends primarily on the GCC testsuite harness plus whatever target capability checks are encoded in its `dg-*` directives.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `cannot tail-call.*return value must be a call`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Primary harness action: `compile { target { c || c++11`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
