# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/builtin-convertvector-1.c

## Purpose
- Exercises runtime behavior under the GCC testsuite harness.
- The file targets vector-language extensions and conversion/shuffle diagnostics or execution.

## Important APIs/Data Structures
- Locally defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `main`.
- Compiler builtins exercised directly: `__builtin_convertvector`.
- Attributes appear in the source, including `vector_size (4 * sizeof (int`, `vector_size (4 * sizeof (unsigned int`, `vector_size (4 * sizeof (float`, `vector_size (4 * sizeof (double`, `vector_size (256 * sizeof (long long`, `vector_size (256 * sizeof (double`.

## Control Flow
- Local function flow summary: `f1`: calls `__builtin_convertvector`. `f2`: calls `__builtin_convertvector`. `f3`: calls `__builtin_convertvector`. `f4`: calls `__builtin_convertvector`. `f5`: calls `__builtin_convertvector`. `f6`: calls `__builtin_convertvector`. `f7`: calls `__builtin_convertvector`. `f8`: calls `__builtin_convertvector`.

## Dependencies
- Target/harness gating appears via directives such as `dg-skip-if "double support is incomplete" { "avr-*-*"`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do run`; `dg-skip-if "double support is incomplete" { "avr-*-*"`.

## Risks
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `run`.
- Environment gating: `dg-skip-if "double support is incomplete" { "avr-*-*"`.
