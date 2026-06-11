# Research: sources/bpf-next/drivers/video/fbdev/sis/initextlfb.c

Source group: `group-003500-74ad07814b7c`
Grouped report: `Docs/researches/groups/group-003500-74ad07814b7c_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/initextlfb.c`
- Purpose: Linux fbdev-specific helpers that translate SiS internal mode tables into fbdev timing data and totals.
- Important symbols: `sisfb_mode_rate_to_dclock()` returns pixel clock in kHz from mode/rate; `sisfb_mode_rate_to_ddata()` fills `struct fb_var_screeninfo`; `sisfb_gettotalfrommode()` reconstructs horizontal/vertical totals from CRT1 register tables.
- Dependencies: requires initialized `SiS_Private` via `SiSInitPtr()`, mode lookup via `SiS_SearchModeID()`, reference tables (`SiS_EModeIDTable`, `SiS_RefIndex`, `SiS_VCLKData`, `SiS_CRT1Table`), and `SiS_Generic_ConvertCRData()`. Uses `HaveWideTiming`, `DoubleScanMode`, and `InterlaceMode` from `initdef.h`.
- Configuration: `CONFIG_FB_SIS_315` remaps mode numbers `0x5a -> 0x50` and `0x5b -> 0x56`, indicating compatibility aliases for 315-family builds.
- Integration role: bridges the vendor timing tables into standard fbdev fields such as `sync`, `vmode`, totals, and clock, likely for validation, reporting, or userspace-facing mode info.
- Risks: `rateindex` is decremented when nonzero, so callers must use the expected one-based convention; failure paths fall back to `65000` or `0`, which can mask lookup problems; polarity bits are read via raw constants `0x8000`/`0x4000` instead of symbolic sync macros.
- Study notes: the wide-timing branch is important: widescreen modes may ignore requested refresh and pick `_WIDE` timing tables when `SiS_UseWide == 1`.
