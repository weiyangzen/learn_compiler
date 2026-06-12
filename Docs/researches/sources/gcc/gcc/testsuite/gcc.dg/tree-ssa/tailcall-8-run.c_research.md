# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/tailcall-8-run.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tail-call discovery and transformation. The main exercised entry points are start, f_direct, f_indirect, f_void, and main, and the harness uses `-O2` plus `no explicit tree dump` to check that the optimized IR matches the intended transformation.

## Important APIs/Data Structures
- Function definitions: start, f_direct, f_indirect, f_void, and main.
- Data structures and type-level machinery include struct types s.
- Compiler/runtime built-ins referenced: __builtin_abort.

## Control Flow
- The executable kernel uses conditional branches, runtime self-check aborts, and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `f_direct` asserts behavior at runtime with `__builtin_abort`.
- `f_indirect` asserts behavior at runtime with `__builtin_abort`.
- `f_void` asserts behavior at runtime with `__builtin_abort`.

## Dependencies
- The harness also compiles additional source companions: tailcall-8.c.
- It depends on GCC-recognized built-ins such as __builtin_abort, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `run `.
- Compiler invocation is shaped by `dg-options`: -O2.

## Risks
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.
- The observable result assumes GCC preserves the intended distinction between provably dead paths and runtime traps; changes in VRP or CFG cleanup can invalidate the exact dump pattern.

## Test/Build Signals
- `dg-do`: run .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: none.
- Additional compiled sources: tailcall-8.c.
- No file-local `dg-final` assertions are present; build/test meaning is supplied by including or companion tests.
