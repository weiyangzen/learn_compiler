# Research: sources/binutils-gdb/include/vms/eisd.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eisd.h`
- Purpose: external format for Extended Image Section Descriptors, including both normal and global-section variants.
- Important symbols: flag bits `EISD__M_*`, length constants (`EISD__K_LEN`, `EISD__K_MAXLENGLBL`, `EISD__K_GBLNAMLEN`), version constants, match-control enums, section-type enums, and byte-offset macros.
- Data model: `struct vms_eisd` covers header/version, section size, virtual address, flags, VBN, control bytes, then optional global-section metadata `ident` and `gblnam`.
- Integration role: `eihd.isdoff` presumably points to a list of these descriptors; `internal.h` mirrors this file in parsed host-endian form.
- Risks/study notes: one struct represents multiple logical lengths, so consumers must use `eisdsize`/record type rather than assuming the trailing global-section fields are always present.
