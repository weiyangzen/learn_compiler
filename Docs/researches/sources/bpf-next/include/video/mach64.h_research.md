# Research: sources/bpf-next/include/video/mach64.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/mach64.h`
Purpose: exhaustive register, field, chip-ID, engine, DAC/PLL, overlay, capture, and LCD definitions for ATI Mach64-family hardware. The most important content is the huge MMIO register map, chip identification constants/macros (`*_CHIP_ID`, `IS_XL`, `IS_MOBILITY`), CRTC/interrupt/PLL/DAC field masks, and 2D engine pixel/ROP definitions used to program display and acceleration state. Integration role is direct hardware programming across multiple ASIC generations, with comments encoding family-specific aliasing; risks are the sheer density of aliases and variant-specific reuse, plus the visible malformed macro `#define MACH64_CT 3Restore`, which would be a compile-time hazard if present as shown. Study note: separate CRTC/timing, PLL/clock, 2D engine, and LCD/mobile blocks when tracing usage.
