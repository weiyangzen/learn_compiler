# Research: sources/binutils-gdb/gold/testsuite/x86_64_gd_to_le.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/x86_64_gd_to_le.s`
- Purpose: x86-64 TLS fixture for GD/TLSDESC-to-LE relaxation.
- Symbols/config: `_start` uses `foo@TLSDESC`/`@TLSCALL`, TLS variable `foo` in `.tdata`. Integration: linker should relax descriptor loads/calls into immediate LE form when possible. Risk/study: includes unusual registers like `%r29`, likely to ensure pattern handling is generic rather than hardcoded to common regs.
