# Research: sources/binutils-gdb/gdb/testsuite/gdb.btrace/tailcall-only.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/tailcall-only.c`
C source that encourages a multi-hop tail-call chain via `bar_1 -> bar -> foo_1 -> foo`, all `noinline`. `main` stores `answer = foo(); answer += 1;`, so the trace should preserve tail-call semantics instead of normal frames. Risk is optimization-dependent, which is why assembly snapshots also exist.
