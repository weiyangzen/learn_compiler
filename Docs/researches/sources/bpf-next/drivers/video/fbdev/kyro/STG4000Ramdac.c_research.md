# Research: sources/bpf-next/drivers/video/fbdev/kyro/STG4000Ramdac.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000Ramdac.c`
- Purpose: RAMDAC/primary-surface setup for STG4000, including pixel format, primary surface geometry, DAC PLL, cursor defaults, and stream on/off control.
- Important symbols: `InitialiseRamdac()`, `DisableRamdacOutput()`, `EnableRamdacOutput()`, plus global `STG_PIXEL_BUS_WIDTH` and `REF_CLOCK`.
- Dependencies: `ProgramClock()` from the init module, STG register macros, and `video/kyro.h` timing data supplied indirectly through callers.
- Integration role: invoked from Kyro mode-set flow before VTG programming.
- Risks/study notes: only 16 and 32 bpp are supported here. Primary-size programming assumes stride equals visible width. DAC enable/disable is just a stream-control bit toggle, so higher-level code must sequence it carefully around timing changes.
