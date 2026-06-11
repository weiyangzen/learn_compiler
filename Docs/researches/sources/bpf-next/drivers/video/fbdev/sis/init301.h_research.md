# Research: sources/bpf-next/drivers/video/fbdev/sis/init301.h

Source group: `group-003500-74ad07814b7c`
Grouped report: `Docs/researches/groups/group-003500-74ad07814b7c_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/init301.h`
- Purpose: declaration hub for `init301.c`, covering CRT2/video-bridge/LCD/TV/DDC support for SiS fbdev initialization.
- Important symbols: CRT2 control (`SiS_UnLockCRT2`, `SiS_EnableCRT2`, `SiS_DisableBridge`, `SiS_SetCRT2Group`), mode/timing lookup (`SiS_GetRatePtr`, `SiS_GetVCLK2Ptr`, `SiS_GetResInfo`), bridge-state derivation (`SiS_GetVBInfo`, `SiS_GetLCDResInfo`, `SiS_SetTVMode`, `SiS_SetYPbPr`), Chrontel accessors (`SiS_SetCH700x`, `SiS_GetCH701x`, `SiS_SetCH70xxANDOR`), DDC helpers (`SiS_DDC2Delay`, `SiS_ReadDDC1Bit`, `SiS_HandleDDC`).
- Configuration: feature surface depends on `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`; Chrontel GPIO and backlight helpers are gated by those config symbols.
- Dependencies: includes `initdef.h`, `vgatypes.h`, `vstruct.h`, `sis.h`, `<video/sisfb.h>`, Linux types/fb headers, and low-level I/O via `<asm/io.h>`. Most APIs revolve around `struct SiS_Private`.
- Integration role: sits between core mode-set logic and hardware-specific bridge programming; it exposes the second-head/TV/LCD path used by the rest of the driver and shares several externs with `init.c`.
- Risks: this header couples many subsystems through shared mutable `SiS_Private` state and compile-time conditionals; missing/incorrect config or bridge type detection can easily select the wrong helper set.
- Study notes: track which functions are only bridge discovery versus actual register programming; the split between SiS bridge support and Chrontel support is explicit in the prototype groups.
