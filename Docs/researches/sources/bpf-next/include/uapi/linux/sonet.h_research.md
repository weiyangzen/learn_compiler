# Research: sources/bpf-next/include/uapi/linux/sonet.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/sonet.h`
Purpose: SONET/SDH physical-layer userspace control ABI. Important symbols: packed `struct sonet_stats`, `_IOR/_IOWR/_IOW` commands like `SONET_GETSTAT`, `SONET_SETDIAG`, framing constants, and error-insertion flags; it implicitly relies on ATM ioctl constants/macros supplied elsewhere. Integration role: control/statistics channel for SONET PHY drivers. Risks/study: packed struct layout and external dependencies like `ATMIOC_PHYTYP`/`_IO*` must match exactly; the macro-generated field list is the main reusable pattern.
