# Research: sources/binutils-gdb/sim/testsuite/h8300/movsd.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/movsd.s`
- Purpose/integration: tests `movsd.b` string move on `h8sx` in two modes: count-limited stop and null-terminated completion that branches to a supplied displacement target.
- Important symbols/deps: `.data` `src`, `dst1`, `dst2`; `er5`/`er6` are pointers and `r4` is remaining count; control-flow integration is central because success arrives via the `movsd.b` branch target labels.
- Risks/study notes: strong for simulator control-flow semantics of string instructions, but only byte mode is covered here; the second case also shows that `r4` is left nonzero (`0xa5a50002`) after early termination on NUL, which is an important behavioral detail to preserve.
