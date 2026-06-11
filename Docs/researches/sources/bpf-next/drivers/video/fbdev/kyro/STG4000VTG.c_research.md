# Research: sources/bpf-next/drivers/video/fbdev/kyro/STG4000VTG.c

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000VTG.c`
- Purpose: vertical/horizontal timing generator control for STG4000.
- Important symbols: `DisableVGA()`, `StopVTG()`, `StartVTG()`, and `SetupVTG()`; the latter converts `struct kyrofb_info` timing fields into DAC horizontal/vertical timing registers and sync polarity bits.
- Dependencies: `video/kyro.h` for timing fields and `STG4000Reg.h` for register access.
- Integration role: called after RAMDAC init in the Kyro mode-set path to program active timings, then start sync generation.
- Risks/study notes: `SetupVTG()` includes a hardcoded margin adjustment for 640x480 at 60/72 Hz, indicating hardware-specific tuning. Timing values are trusted; there is no internal validation.
