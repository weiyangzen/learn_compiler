# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/ssa-lim-20.c

## Purpose
This file is a GCC `gcc.dg/tree-ssa` testsuite input that targets loop invariant motion and store/load motion. The main exercised entry points are func, and the harness uses `-O2` plus `-fdump-tree-lim2-details` to check that the optimized IR matches the intended transformation. Local comments frame the intent as: Test that `count' is not hoisted out of loop when bb is cold.

## Important APIs/Data Structures
- Function definitions: func.
- Data structures and type-level machinery include struct types obj.
- Compiler/runtime built-ins referenced: __builtin_expect.

## Control Flow
- The executable kernel uses conditional branches and `for` loops to create the SSA shapes that the target pass should rewrite or preserve.
- `func` iterates to expose loop transformations.

## Dependencies
- It depends on GCC-recognized built-ins such as __builtin_expect, which are part of the optimization contract under test.

## Integration Points
- DejaGnu integration is driven by `dg-do` mode `compile  `.
- Compiler invocation is shaped by `dg-options`: -O2 -fdump-tree-lim2-details.
- Pass/fold success is observed through final dump scans, especially /* { dg-final { scan-tree-dump-not "Executing store motion of" "lim2"  }  } */.

## Risks
- The test is brittle with respect to dump spelling and pass naming, because success is judged by matching textual tree-dump fragments rather than a semantic oracle.
- Volatile memory accesses constrain optimization freedom, so pass changes that are otherwise valid may still fail this test if side-effect ordering shifts.

## Test/Build Signals
- `dg-do`: compile  .
- Optimization level(s): -O2.
- Tree dump / statistics outputs requested: -fdump-tree-lim2-details.
- Key final assertions: { dg-final { scan-tree-dump-not "Executing store motion of" "lim2"  }  }.
