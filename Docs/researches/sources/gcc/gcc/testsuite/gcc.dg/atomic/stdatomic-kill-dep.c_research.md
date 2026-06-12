# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-kill-dep.c

## Purpose
This runtime smoke test checks that `kill_dependency` is available and preserves the value it is given. The file focuses on API semantics rather than observable reordering behavior.

## Important APIs/Data Structures
- ``kill_dependency` from `<stdatomic.h>`.`
- `_Atomic int `a` initialized with `ATOMIC_VAR_INIT (1)` and plain int `b`.`

## Control Flow
`main` assigns `kill_dependency (a)` into `b` and aborts unless the result remains `1`.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
It validates the standard-library surface GCC provides for dependency-killing operations on atomics. The opening source comment frames the testcase as: Test atomic_kill_dependency..

## Risks
Because the semantic surface is tiny, this file mainly guards against missing declarations or incorrect type propagation. More advanced dependency-ordering effects are not observable here.

## Test/Build Signals
The primary harness mode is `dg-do run `.
