# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zicfisslp-64.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zicfisslp-64.s`
Purpose: 64-bit counterpart to the previous file, adding `.d` forms of `ssamoswap`. Symbols/config: `.option arch, rv64...`; includes both `(a0)` and `0(a0)` spellings plus compressed and `lpad` blocks. Dependencies/integration: validates RV64-only opcodes and option-scoped architecture changes. Risks/study: good width-specific regression target; same structural role as the RV32 file.
