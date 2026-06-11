# Research: sources/bpftrace/tests/pid_filter_pass.cpp

Source group: `group-004700-115946e16726`
Grouped report: `Docs/researches/groups/group-004700-115946e16726_research.md`

## `sources/bpftrace/tests/pid_filter_pass.cpp`
- Purpose: tests whether the PID filter pass injects `pid != target_pid` guards only for the intended probe classes.
- Important symbols: pipeline through parse, attachpoint expansion, field analysis, and `CreatePidFilterPass()`; `MockProcMon` supplies the target PID; matcher expects a top-level `If(Binop(NE, Builtin("pid"), Integer(1)), ...)`.
- Dependencies: `pid_filter_pass.h`, probe/attachpoint passes, `ast_matchers.h`, `mocks.h`, `parser.h`.
- Integration role: verifies an AST rewrite that constrains eligible probe programs to a monitored process.
- Risks/study notes: coverage is driven by hardcoded “filter” vs “no filter” probe lists; the test checks transformed AST shape, so even harmless refactors to wrapping structure could break it.
