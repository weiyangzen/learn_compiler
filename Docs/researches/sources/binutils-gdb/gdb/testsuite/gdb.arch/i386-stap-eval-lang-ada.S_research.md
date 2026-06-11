# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-stap-eval-lang-ada.S

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-stap-eval-lang-ada.S`
Purpose: frozen assembly testcase for SystemTap SDT probe argument parsing, specifically an EBP-relative displacement string. `main` initializes `-4(%ebp)` to `40`, emits a `.note.stapsdt` probe with argument string `"-4@-4(%ebp)"`, then returns. Integration role is GDB’s probe-expression language selection/evaluation; risk is that the exact note payload string is the test contract.
