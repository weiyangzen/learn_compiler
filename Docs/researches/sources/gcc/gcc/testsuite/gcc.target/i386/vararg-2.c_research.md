# Research: sources/gcc/gcc/testsuite/gcc.target/i386/vararg-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/vararg-2.c` is a runtime ABI regression for x86 variadic calling conventions. It exercises how scalar, vector, or aggregate arguments cross varargs boundaries and then checks that the callee observes the expected values when compiled for the requested target options.

## Important APIs/Data Structures
- Defined functions: `test, foo, sse2_test`.
- File-scope state or operands under test: `n1`.
- GCC attributes that shape semantics: `noinline`.

## Control Flow
Execution flows from a small caller into one variadic callee that reads arguments through the target ABI rules, then into a test wrapper that compares the observed values against expected results and aborts on mismatch. `noinline` and related attributes keep the ABI boundary visible to the compiler.

## Dependencies
- Direct compile options: `"-w -msse2"; additional "-mpreferred-stack-boundary=2" { target ia32 }`.
- Effective-target guards: `sse2`.
- Headers used to expose target APIs or harness helpers: `sse2-check.h, stdarg.h, emmintrin.h`.

## Integration Points
The test integrates frontend parsing, ABI lowering, optimization, and the DejaGnu runtime harness. Correctness depends on GCC preserving the intended calling convention and data layout all the way through executable code.

## Risks
- Runtime ABI tests can expose target-specific differences in stack alignment, register passing, or feature availability, so they may fail on misconfigured simulators or unsupported hardware configurations.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-w -msse2"; additional "-mpreferred-stack-boundary=2" { target ia32 }`.
- Effective-target requirements: `sse2`.
- `dg-final` and related checks: 0 parsed directives; 0 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
