# Research: sources/bpftrace/src/util/fd.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/fd.h`
RAII wrapper for raw file descriptors with move-only ownership and implicit `int` conversion. It depends only on `close(2)` and `assert`. Integration role: simplifies pidfd/pipe/fd lifetime management in process utilities. Risk: `get()` asserts on invalid state, so moved-from misuse is fatal in debug builds.
