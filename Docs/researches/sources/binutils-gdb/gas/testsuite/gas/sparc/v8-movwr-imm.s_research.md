# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/v8-movwr-imm.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/v8-movwr-imm.s`
Purpose: tests `mov` and `wr` aliases toward special registers using register and immediate operands. Important symbols/config: `%asr1/%y/%psr/%wim/%tbr` with `%l0`, `%g0`, `0`, and `-1`. Dependencies/integration: alias expansion and operand-order normalization. Risks/study notes: important for compatibility with manual-specified V8 aliases.
