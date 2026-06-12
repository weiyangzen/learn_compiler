# Research: sources/gcc/gcc/testsuite/gcc.dg/volatile3.c

## Purpose
This compile-only SSA dump test ensures that volatility is not incorrectly attached to the computed address when forming a pointer to an element of a volatile array.

## Important APIs/data structures
- Global `volatile int *q;`.
- `foo(int i)` declares `volatile int a[2];`, computes `volatile int *p = &a[i];`, and assigns `q = p;`.
- The final scan asserts the SSA dump does not contain `{v}`.

## Control flow
- The function builds an address into a volatile array and stores the pointer globally.
- The test inspects the SSA dump rather than executing the code.

## Dependencies
- Depends on tree SSA dump output and correct separation between volatile object access and non-volatile address computation.

## Integration points
- Complements `volatile2.c` by testing that GCC keeps volatile markings where needed but does not propagate them onto plain address values.

## Risks
- Dump syntax changes could affect the scan.
- The test covers one narrow indexing pattern.

## Test/build signals
- `dg-do compile`.
- `dg-options "-fdump-tree-ssa"`.
- `dg-final { scan-tree-dump-not "{v}" "ssa" }`.
