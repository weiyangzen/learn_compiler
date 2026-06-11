# Research: sources/binutils-gdb/gdb/testsuite/gdb.disasm/hppa.s

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.disasm/hppa.s`
Purpose: very large HPPA disassembly corpus. It exports many labeled test blocks spanning memory ops, branches, nullified conditions, arithmetic, bitfield ops, system control, FPU operations, SFU/coproc instructions, and assorted architecture quirks. Study note: this file is essentially a hand-crafted opcode coverage matrix; maintainers should treat labels as semantic buckets for expected disassembly output.
