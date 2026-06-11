# Research: sources/binutils-gdb/gdb/syscalls/mips-n32-linux.xml.in

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/mips-n32-linux.xml.in`
Input/source list for MIPS n32 numbering. It mirrors the generated n32 table’s names and numbers but has no `groups`, making the ABI table easier to diff against kernel sources while leaving categorization external. Dependencies are the MIPS kernel syscall table and the local DTD. Integration role is the raw feed for generated output. Risk: the visible repeated syscall families and wide numbering gaps make this file easy to misread during manual review; study it by ranges (`6000` core ABI, `6200` later additions, `6403+` time64) rather than alphabetically.
