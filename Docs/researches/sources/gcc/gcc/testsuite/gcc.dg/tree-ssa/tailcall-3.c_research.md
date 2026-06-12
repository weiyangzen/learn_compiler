# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/tailcall-3.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets tail-call discovery and transformation. The main exercised entry points are foo, boo, and main, and the harness uses `-O2` plus `no explicit tree dump` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: The return argument needs a type conversion which on some targets (e.g. s390) needs additional code.  So it is invalid to do tail

## Important APIs/Data Structures
- Function definitions: foo, boo, and main.
- Notable attributes: noinline.

## Control Flow
- The executable kernel uses conditional branches and self-recursive calls to create the SSA shapes that the target pass should rewrite or preserve.
- `foo` returns a value derived from the optimized path.
- `boo` returns a value derived from the optimized path.

## Dependencies
- External linkage points declared in the file include extern void abort (void).

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `run `.
- Compiler invocation is shaped by `dg-options`: -O2.

## Risks
- The primary risk is pass-order sensitivity: unrelated canonicalization can legitimately change the dump without changing user-visible behavior, which would still break the test.

## Test/Build Signals
- `dg-do`: run .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: none.
- No file-local `dg-final` assertions are present; build/test meaning is supplied by including or companion tests.
