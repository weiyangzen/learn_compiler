# Research: sources/gcc/gcc/testsuite/gcc.dg/volatile2.c

## Purpose
This compile-only optimization test ensures a volatile store remains marked volatile in the optimized tree dump.

## Important APIs/data structures
- `struct GTeth_desc { unsigned ed_cmdsts; };`
- `struct GTeth_softc { struct GTeth_desc txq_desc[32]; };`
- `foo(struct GTeth_softc *sc)` creates `volatile struct GTeth_desc *p = &sc->txq_desc[0];` and stores `0` into `p->ed_cmdsts`.
- The test scans the optimized dump for the `{v}` volatile marker.

## Control flow
- Only one assignment exists in `foo`.
- The test does not run the code; it compiles with `-O2` and inspects the dump.

## Dependencies
- Depends on GCC dump infrastructure and volatile annotation persistence through optimization.

## Integration points
- Guards the optimizer against accidentally stripping volatility from stores through a volatile-qualified pointer.

## Risks
- Dump-format changes could affect the scan pattern.
- The test checks presence of a volatile marker, not the full optimized shape.

## Test/build signals
- `dg-do compile`.
- `dg-options "-O2 -fdump-tree-optimized"`.
- `dg-final { scan-tree-dump "{v}" "optimized" }`.
