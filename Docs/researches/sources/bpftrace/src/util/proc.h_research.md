# Research: sources/bpftrace/src/util/proc.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/proc.h`
Declares abstract `Proc` and `ChildProc` interfaces plus factory functions. It defines the higher-level lifecycle contract for external processes. Study note: `wait()` returning `Result<bool>` distinguishes timeout from process exit cleanly.
