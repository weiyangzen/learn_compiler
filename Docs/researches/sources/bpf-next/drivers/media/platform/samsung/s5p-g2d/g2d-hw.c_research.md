# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d-hw.c

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d-hw.c`
- Purpose: minimal MMIO helper layer for the G2D engine: reset, source/destination geometry, addresses, ROP, flip, stretch, command, start, and IRQ clear.
- Important symbols: `g2d_reset`, `g2d_set_src_size`, `g2d_set_dst_size`, `g2d_set_v41_stretch`, `g2d_start`, `g2d_clear_int`.
- Dependencies/integration: called from `device_run()` in `g2d.c`; register offsets come from `g2d-regs.h`, frame metadata from `g2d.h`.
- Risks/study notes: scaling ratios divide by destination crop width/height, so zero-sized selections would be hazardous. Source/destination coordinate packing uses only low 12 bits.
