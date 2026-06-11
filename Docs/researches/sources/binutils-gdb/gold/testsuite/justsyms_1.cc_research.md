# Research: sources/binutils-gdb/gold/testsuite/justsyms_1.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/justsyms_1.cc`
Purpose: runtime test of `--just-symbols`. It asserts `justsyms_string` resolves to a fixed address (`0x100` in this file), installs a SIGSEGV handler, and expects memory access to fault because only symbol values, not backing contents, were imported; integration is kernel-style `-R`/`--just-symbols` usage. Risk/study: success relies on faulting, so environment differences in signal behavior matter.
