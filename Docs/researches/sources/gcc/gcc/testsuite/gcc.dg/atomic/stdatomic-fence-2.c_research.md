# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-fence-2.c

## Purpose
This runtime smoke test checks that both standard fence APIs are available and executable for every legal memory order. The `stdatomic-fence-2.c` variant specifically verifies parenthesized out-of-line spellings.

## Important APIs/Data Structures
- ``atomic_thread_fence` and `atomic_signal_fence`.`
- `All six standard memory orders from relaxed through seq_cst.`
- `The file intentionally uses parenthesized out-of-line spellings.`

## Control Flow
`main` simply invokes the thread fence and signal fence for each memory order and returns success if the program executes normally. There are no data checks because the purpose is API availability and call lowering rather than behavior under contention.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file validates the standard header surface and the compiler's ability to lower fence calls in expression form, including the parenthesized spelling that bypasses macro-style surprises in the `-2` variant. The opening source comment frames the testcase as: Test atomic_*_fence routines for existence and execution with each valid memory model.  Out-of-line function calls..

## Risks
These tests are intentionally lightweight, so they mainly catch missing declarations, illegal macro expansion, or bad lowering. More subtle ordering bugs would need separate multithreaded tests.

## Test/Build Signals
The primary harness mode is `dg-do run `.
