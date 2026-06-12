# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/builtin-shufflevector-2.c

## Purpose
- Exercises runtime behavior under the GCC testsuite harness.
- The file targets vector-language extensions and conversion/shuffle diagnostics or execution.

## Important APIs/Data Structures
- Locally defined functions: `foo`, `main`, `vector`.
- Named data structures in local text: typedefs `C`, `V`, `U`.
- Compiler builtins exercised directly: `__builtin_shufflevector`, `__builtin_abort`.
- Attributes appear in the source, including `__vector_size__ (8`, `__vector_size__ (32`.

## Control Flow
- Local function flow summary: `foo`: calls `__builtin_shufflevector`. `main`: if x1; for x1; aborts on mismatch; calls `foo`, `__builtin_abort`. `vector`: mostly straight-line expressions/returns.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do run`; `dg-prune-output "MMX vector (argument|return) without MMX enabled changes the ABI"`.

## Risks
- Primary risk is semantic drift between the narrow test pattern here and future compiler canonicalization or feature evolution.

## Test/Build Signals
- Declared test action: `run`.
