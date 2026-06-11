# Research: sources/binutils-gdb/gdb/features/or1k-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/or1k-core.xml`
OpenRISC 1000 core feature `org.gnu.gdb.or1k.group0` with 32 GPRs, `ppc`, `npc`, and status register `sr`. The important schema element is `sr_flags`, a 32-bit flag layout with named bits and a `CID` bitfield. It integrates as the entire visible architectural state for OR1K target descriptions; risk is that status semantics are encoded only partly, so reserved/unspecified bits must be preserved elsewhere.
