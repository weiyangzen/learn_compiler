# Research: sources/binutils-gdb/gas/testsuite/gas/frv/fr405-insn.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/frv/fr405-insn.s`
Purpose: focused positive test for FR405-only DSP/media instructions. Symbols/config: exercises `smu`, `smass`, `smsss`, `slass`, `scutss`, `addss`, `subss`. Dependencies/integration: confirms opcode table gating for the FR405 subset. Risks/study: tiny file, so failures usually indicate target-feature masking rather than generic parser issues.
