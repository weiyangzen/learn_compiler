# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zihintntl-base.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zihintntl-base.s`
Purpose: baseline encoding test showing `Zihintntl` hints as plain `add`/`c.add` encodings. Symbols/config: `target`; comments map hint mnemonics to base instructions, and `.option arch, +zca` scopes compressed forms. Dependencies/integration: tests raw instruction encoding without hint aliases. Risks/study: useful to compare with `zihintntl.s`, which uses the aliases directly.
