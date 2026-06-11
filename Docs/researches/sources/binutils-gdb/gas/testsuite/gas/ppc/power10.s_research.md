# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/power10.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/power10.s`
Purpose: positive POWER10 opcode coverage, especially sync/wait aliases and cache variants. Symbols/config: `slbiag`, `paste.`, `dcbfps/dcbstps`, named sync aliases (`hwsync/lwsync/ptesync/...`), named wait aliases (`pause_short`, `waitrsv`). Integration role: checks alias canonicalization and new POWER10 opcodes. Risks/study: many lines test that friendly mnemonics collapse to the correct `sync`/`wait` encodings.
