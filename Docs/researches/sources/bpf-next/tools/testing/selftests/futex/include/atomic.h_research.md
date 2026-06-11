# Research: sources/bpf-next/tools/testing/selftests/futex/include/atomic.h

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/include/atomic.h`
Purpose: simple GCC builtin wrappers for integer atomics used by older futex tests.

Important symbols/configuration: `atomic_t`, `ATOMIC_INITIALIZER`, `atomic_cmpxchg`, `atomic_inc`, `atomic_dec`, `atomic_set`.

Dependencies: GCC sync builtins.

Integration role: compatibility shim for legacy-style futex tests that predate C11 atomics.

Risks: only supports `int`-sized atomics and uses older `__sync_*` builtins.

Study notes: tiny but central to waiter/waker counters in PI tests.
