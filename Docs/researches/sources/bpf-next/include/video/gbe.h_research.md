# Research: sources/bpf-next/include/video/gbe.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/gbe.h`
Purpose: MMIO layout and bitfield vocabulary for SGI GBE graphics backend hardware. The core symbols are `struct sgi_gbe` with large padding regions to preserve register offsets, `MASK`/`GET`/`SET` plus `GET_GBE_FIELD`/`SET_GBE_FIELD`, the many `GBE_*_MSB/LSB` field definitions, and `struct gbe_timing_info` for display timing/PLL programming. Dependencies are implicit (`uint32_t`, `u32` must already exist); integration is direct register programming for timing, DMA planes, cmap/gamma/cursor/capture blocks; risks are offset-sensitivity, volatile-without-barriers, and shift macros that assume sane field widths. Study note: follow consumers of `gbe_timing_info`, `mode_regs`, `cmap`, and `gmap` together, since they define most of the visible programming model.
