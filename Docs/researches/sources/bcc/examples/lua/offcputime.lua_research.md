# Research: sources/bcc/examples/lua/offcputime.lua

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/lua/offcputime.lua`
- Purpose: summarizes off-CPU time per stack trace using a finish-task-switch kprobe.
- Key symbols/config: BPF maps `counts`, `start`, `stack_traces`; `FILTER` is string-substituted from CLI args (`pid` or `user-only`); user space resolves kernel symbols and optionally prints folded-ish output.
- Integration/risk/study notes: sample only uses kernel stacks in current code; off-CPU accounting depends on scheduler hook fidelity and can miss events if `start` bookkeeping is filtered or evicted.
