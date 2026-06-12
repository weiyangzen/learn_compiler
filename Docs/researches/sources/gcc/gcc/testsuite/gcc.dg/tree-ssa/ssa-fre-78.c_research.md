# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-fre-78.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets full redundancy elimination on SSA form. The main exercised entry points are foo and main, and the harness uses `-O3` plus `no explicit tree dump` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: We support arbitrary punning through unions when it happens through the union type and thus p == q is valid here.

## Important APIs/Data Structures
- Function definitions: foo and main.
- Data structures and type-level machinery include struct types A and B and at least one union-based view conversion.
- Compiler/runtime built-ins referenced: __builtin_abort.
- Notable attributes: noipa.

## Control Flow
- The executable kernel uses conditional branches, runtime self-check aborts, and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path.
- `main` returns a value derived from the optimized path and asserts behavior at runtime with `__builtin_abort`.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_abort, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `run `.
- Compiler invocation is shaped by `dg-options`: -O3 -fstrict-aliasing.

## Risks
- Type punning, vector reinterpretation, or alias-sensitive memory accesses can make the expected fold depend on GCC-specific alias and representation rules.
- The observable result assumes GCC preserves the intended distinction between provably dead paths and runtime traps; changes in VRP or CFG cleanup can invalidate the exact dump pattern.

## Test/Build Signals
- `dg-do`: run .
- Optimization level(s): -O3.
- Tree dump / statistics outputs requested: none.
- No file-local `dg-final` assertions are present; build/test meaning is supplied by including or companion tests.
