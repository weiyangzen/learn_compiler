# Research: sources/bpf-next/tools/include/uapi/linux/erspan.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/erspan.h`
Purpose: describes ERSPAN tunnel metadata, especially version 2/type III metadata mode. Important symbols are `struct erspan_md2` and `struct erspan_metadata`; dependencies are `linux/types.h` and `asm/byteorder.h` for endianness and bitfield layout. Integration role: provides the userspace/kernel ABI for ERSPAN metadata carriers, including v1 index mode and v2 structured metadata. Risks/study notes: the bitfields are explicitly endian-conditional, so any mirror implementation must match `__LITTLE_ENDIAN_BITFIELD`/`__BIG_ENDIAN_BITFIELD` exactly or the on-wire metadata will be wrong.
