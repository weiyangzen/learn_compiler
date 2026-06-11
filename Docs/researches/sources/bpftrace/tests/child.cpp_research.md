# Research: sources/bpftrace/tests/child.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/child.cpp`
- Purpose: tests `util::ChildProc`/`create_child()` process lifecycle behavior.
- Key symbols: fixture resolves helper binaries (`true`, `false`, `wait10`); tests cover spawn failures, success/error exits, termination, destructor cleanup, pre-exec signal handling, STOP/CONT handling, ptrace-start mode, and PATH ambiguity with symlinks.
- Integration/risk/study notes: this is OS-facing runtime coverage for subprocess management used by tooling/runtime helpers. It depends on `/proc/self/exe`, signals, `waitpid`, filesystem semantics, and temp PATH mutation, so failures can be platform-sensitive.
