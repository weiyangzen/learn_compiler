# Research: sources/bpftrace/src/util/result.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/result.h`
Wraps LLVM `Expected`/`Error` as project-level `Result`, `OK`, `ErrorInfo`, `make_error`, `SystemError`, `handleErrors`, and `consumeError`. This is the dominant non-exception error-handling layer across the repository. Risk: the codebase mixes this with thrown exceptions; understanding which subsystems are exception-based vs `Result`-based matters during refactors.
