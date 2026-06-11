# Research: sources/binutils-gdb/gas/testsuite/gas/i386/prefix64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/prefix64.s`
Purpose: 64-bit analogue of `prefix32.s`, adding `addr32`, `jrcxz`, and `{disp16}` on `nop`. Important symbols/config: labels `.Lrep_ret` and `.Ldata16`; integration role: verifies prefix behavior in x86-64 mode; risks/study notes: smaller than `prefix32.s` because segment/old-arch sections are omitted.
