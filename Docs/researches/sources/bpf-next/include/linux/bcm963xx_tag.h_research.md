# Research: sources/bpf-next/include/linux/bcm963xx_tag.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcm963xx_tag.h`
- Purpose: packed description of Broadcom firmware image tag/header format used by BCM963xx-class images.
- Important symbols: fixed string-length macros, Pirelli-related constants, `BCM963XX_EXTENDED_SIZE`, and `struct bcm_tag` containing textual numeric fields plus multiple CRC32s.
- Dependencies: only `linux/types.h`.
- Integration role: firmware image tooling, parsers, or flash-upgrade code can read/write vendor image headers compatible with Broadcom boot/upgrade expectations.
- Risks: fields are ASCII byte arrays for numeric values, not native integers, except CRC members. The comments show firmware assumptions around rootfs/kernel layout and flashing length; consumers that reinterpret these fields naively may generate unusable images.
- Study notes: the tag is layout-driven. Every offset comment matters for compatibility, and the “kernel first vs rootfs first” note explains why address/length semantics are unintuitive.
