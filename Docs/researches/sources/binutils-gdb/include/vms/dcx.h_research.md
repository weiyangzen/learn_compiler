# Research: sources/binutils-gdb/include/vms/dcx.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/vms/dcx.h`
- Purpose: external Alpha VMS decompression-format record layouts.
- Important symbols: `struct vms_dcxmap` and `struct vms_dcxsbm`.
- Integration role: BFD/VMS support code can parse or emit DCX-related records using exact byte widths.
- Risks/study notes: all fields are raw byte arrays or bytes with no semantic helpers; decoding logic must know endianness/meaning externally.
