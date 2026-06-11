# Research: sources/bpf-next/arch/s390/include/uapi/asm/vtoc.h

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/vtoc.h`
- UAPI layout header for DASD/VTOC on s390: packed structs model on-disk labels, extents, device constants, format 1/4/5/7 DSCBs, LDL/CDL volume labels, and CMS labels.
- This is binary-layout-critical storage metadata, not algorithmic code; the main risks are packed-field alignment/endian expectations and any consumer assuming host-native layout instead of exact on-disk structure sizes.
