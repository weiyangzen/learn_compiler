# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-yuv.h

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-yuv.h`
- Purpose: YUV constants and public function declarations.
- Important symbols: filter-table offsets, `IVTV_YUV_BUFFER_UV_OFFSET`, update bitmask flags, external `yuv_offset[]`.
- Dependencies: shared by IRQ, ioctl, and UDMA/YUV code.
- Integration role: documents the register-table offsets and the main YUV control entry points.
- Risks: constants are hardware/firmware-specific magic values.
- Study notes: handy reference for where UV data lives relative to Y planes and which update flags drive register programming.
