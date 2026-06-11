## `sources/bpf-next/drivers/video/fbdev/sis/init301.h`
- Purpose: declaration hub for `init301.c`, covering CRT2/video-bridge/LCD/TV/DDC support for SiS fbdev initialization.
- Important symbols: CRT2 control (`SiS_UnLockCRT2`, `SiS_EnableCRT2`, `SiS_DisableBridge`, `SiS_SetCRT2Group`), mode/timing lookup (`SiS_GetRatePtr`, `SiS_GetVCLK2Ptr`, `SiS_GetResInfo`), bridge-state derivation (`SiS_GetVBInfo`, `SiS_GetLCDResInfo`, `SiS_SetTVMode`, `SiS_SetYPbPr`), Chrontel accessors (`SiS_SetCH700x`, `SiS_GetCH701x`, `SiS_SetCH70xxANDOR`), DDC helpers (`SiS_DDC2Delay`, `SiS_ReadDDC1Bit`, `SiS_HandleDDC`).
- Configuration: feature surface depends on `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`; Chrontel GPIO and backlight helpers are gated by those config symbols.
- Dependencies: includes `initdef.h`, `vgatypes.h`, `vstruct.h`, `sis.h`, `<video/sisfb.h>`, Linux types/fb headers, and low-level I/O via `<asm/io.h>`. Most APIs revolve around `struct SiS_Private`.
- Integration role: sits between core mode-set logic and hardware-specific bridge programming; it exposes the second-head/TV/LCD path used by the rest of the driver and shares several externs with `init.c`.
- Risks: this header couples many subsystems through shared mutable `SiS_Private` state and compile-time conditionals; missing/incorrect config or bridge type detection can easily select the wrong helper set.
- Study notes: track which functions are only bridge discovery versus actual register programming; the split between SiS bridge support and Chrontel support is explicit in the prototype groups.

## `sources/bpf-next/drivers/video/fbdev/sis/initdef.h`
- Purpose: central constant/macro catalog for mode setting and bridge initialization in `init.c`/`init301.c`.
- Important symbols: chip-family tests (`IS_SIS650740660`, `IS_SIS661741660760`), video-bridge type masks (`VB_SIS301`, `VB_SISLVDS`, `VB_SIS30xBLV`), runtime output flags (`SetCRT2ToLCD`, `SetCRT2ToTV`, `SetCRT2ToLCDA`), mode flags (`DoubleScanMode`, `InterlaceMode`, `HaveWideTiming`), TV mode flags (`TVSetPAL`, `TVSetYPbPr750p`, aspect flags), panel ID enums (`Panel_*`), resolution-table indices (`SIS_RI_*`), VCLK indices, BIOS table offsets.
- Configuration/ABI relevance: many bit assignments document register layouts for CR32/35/37/38/39/79/7C/7E and BIOS ROM pointer tables; these values are effectively the contract between driver logic and firmware/hardware tables.
- Dependencies: macro predicates assume a live `SiS_Pr` and, for `SISGETROMW`, a `ROMAddr` byte array in scope; the file is not standalone.
- Integration role: all later code uses these names instead of magic numbers when interpreting bridge type, TV standard, LCD panel type, BIOS layout, and timing-table indices.
- Risks: several flags intentionally alias the same bits in different contexts (`SetDispDevSwitch`/`SetCRT2ToYPbPr525750`, `HotKeySwitch`/`SetCRT2ToLCDA`), so misuse across code paths is easy; comments note some definitions are BIOS- or series-specific.
- Study notes: treat this file as the semantic map for SiS register fields and ROM table structure; when reading implementation code, resolve cryptic bit tests back to these names first.

## `sources/bpf-next/drivers/video/fbdev/sis/initextlfb.c`
- Purpose: Linux fbdev-specific helpers that translate SiS internal mode tables into fbdev timing data and totals.
- Important symbols: `sisfb_mode_rate_to_dclock()` returns pixel clock in kHz from mode/rate; `sisfb_mode_rate_to_ddata()` fills `struct fb_var_screeninfo`; `sisfb_gettotalfrommode()` reconstructs horizontal/vertical totals from CRT1 register tables.
- Dependencies: requires initialized `SiS_Private` via `SiSInitPtr()`, mode lookup via `SiS_SearchModeID()`, reference tables (`SiS_EModeIDTable`, `SiS_RefIndex`, `SiS_VCLKData`, `SiS_CRT1Table`), and `SiS_Generic_ConvertCRData()`. Uses `HaveWideTiming`, `DoubleScanMode`, and `InterlaceMode` from `initdef.h`.
- Configuration: `CONFIG_FB_SIS_315` remaps mode numbers `0x5a -> 0x50` and `0x5b -> 0x56`, indicating compatibility aliases for 315-family builds.
- Integration role: bridges the vendor timing tables into standard fbdev fields such as `sync`, `vmode`, totals, and clock, likely for validation, reporting, or userspace-facing mode info.
- Risks: `rateindex` is decremented when nonzero, so callers must use the expected one-based convention; failure paths fall back to `65000` or `0`, which can mask lookup problems; polarity bits are read via raw constants `0x8000`/`0x4000` instead of symbolic sync macros.
- Study notes: the wide-timing branch is important: widescreen modes may ignore requested refresh and pick `_WIDE` timing tables when `SiS_UseWide == 1`.

## `sources/bpf-next/drivers/video/fbdev/sis/oem300.h`
- Purpose: static OEM tuning data for the SiS 300 series, mainly TV/LCD delay tables, phase tables, filter coefficients, and some product-specific overrides.
- Important symbols: delay tables (`SiS300_OEMTVDelay301`, `SiS300_OEMTVDelayLVDS`, `SiS300_OEMLCDDelay2/3/4/5`), flicker/filter data (`SiS300_OEMTVFlicker`, `SiS300_Filter1`, `SiS300_Filter2`), phase increment tables (`SiS300_Phase1`, `SiS300_Phase2`), custom Barco data (`barco_p1`).
- Dependencies: pure data header; consumers must know index semantics externally. Array ranks imply indexing by TV standard/output/mode families, but those meanings are not self-describing here.
- Integration role: supplies hardware/board-specific coefficients used by initialization code instead of deriving them algorithmically; this is part of the effective hardware programming ABI.
- Risks: most values are opaque magic constants with little metadata; many arrays are repetitive defaults, so accidental index skew would be hard to detect; custom `barco_p1` data shows vendor exceptions that may not generalize.
- Study notes: separate “delay compensation” style tables from “filter/phase” programming tables; if behavior differs by OEM or panel, this header is a likely source.

## `sources/bpf-next/drivers/video/fbdev/sis/oem310.h`
- Purpose: OEM/custom timing data for 315/330/340-era hardware, especially LCD/TV delay compensation and some custom CRT2/LCD timing tables.
- Important symbols: LCD delay tables for different bridge/chip combinations (`SiS310_LCDDelayCompensation_*`), TV delay tables (`SiS310_TVDelayCompensation_*`), anti-flicker and edge tables, Y-filter tables (`SiS310_TVYFilter1/2`), TV phase increment tables (`SiS310_TVPhaseIncr1/2`), custom structs `SiS310_ExtCompaq1280x1024Data` and `SiS310_CRT2Part2_Asus1024x768_3`.
- Dependencies: unlike `oem300.h`, this header depends on struct types from other headers (`struct SiS_LCDData`, `struct SiS_Part2PortTbl`) for the custom timing records.
- Configuration relevance: comments distinguish bridge families (`301`, `301B`, `301LV`, `302LV`) and chipset generations (`650`, `651`, `740`), showing that the data path is selected by both GPU and bridge combination.
- Integration role: provides the series-specific lookup tables consumed during CRT2/LCD/TV initialization, especially where BIOS contents are known wrong or need board overrides.
- Risks: comments explicitly say some BIOS-contained data is wrong and intentionally unused, so table choice is correctness-critical; many entries are marked “guessed” or “unknown,” indicating empirical tuning rather than authoritative specs.
- Study notes: this file is valuable for tracing model-specific quirks; the custom Compaq/Asus tables show that some systems bypass generic timing values entirely.

## `sources/bpf-next/drivers/video/fbdev/sis/sis.h`
- Purpose: top-level internal header for the Linux SiS/XGI fbdev driver, combining hardware constants, register definitions, driver-private state, and shared prototypes.
- Important symbols: version triplet (`VER_MAJOR/MINOR/LEVEL`), debug helpers (`DPRINTK`, `SISFAIL`), PCI/fb accel IDs, register port constants (`SEQ_ADR`, `CRTC_ADR`, `VB_PART*`), SR/CR bit definitions, video-bridge runtime flags (`vbflags`) and static bridge flags (`vbflags2`), `enum _SIS_LCD_TYPE`, heap structs, and the large `struct sis_video_info`.
- Dependencies: includes `<video/sisfb.h>`, `vgatypes.h`, `vstruct.h`, Linux spinlock/fb types, and assumes `SiS_Private`/other SiS tables are defined elsewhere.
- Integration role: this is the cross-module contract for the whole driver. It binds init code, acceleration, heap management, PCI probing, and exported ioctl-facing state through `struct sis_video_info`.
- ABI/binary-tooling relevance: the private struct layout contains userspace-visible bookkeeping (`sisfb_info`, `sisfb_cmd`, `sisfb_id`) plus MMIO/VRAM mapping state and output selection flags; hardware register constants and bridge bitmasks are the low-level programming ABI.
- Risks: the header is very broad and mixes hardware definitions, mode logic, and runtime state; duplicated prototypes appear in multiple declaration blocks; many fields in `struct sis_video_info` are interdependent and mutable, so stale state bugs are plausible.
- Study notes: when analyzing behavior, separate `vbflags` (runtime-detected/current) from `vbflags2` (static bridge capability bits), and `current_*` display state from default/user-requested fields.

## `sources/bpf-next/drivers/video/fbdev/sis/sis_accel.c`
- Purpose: fbdev 2D acceleration implementation for fill/copy/sync operations on SiS 300 and 315-family engines.
- Important symbols: ROP translation tables `sisALUConv` and `sisPatALUConv`, reduced fbdev ROP mapping `myrops`, engine-specific setup/subsequent helpers for screen-to-screen copy and solid fill, exported hooks `fbcon_sis_fillrect`, `fbcon_sis_copyarea`, `fbcon_sis_sync`, plus init/sync wrappers.
- Dependencies: relies heavily on MMIO macros from `sis_accel.h`, shared driver state from `struct sis_video_info`, Linux fbdev helpers `cfb_fillrect`/`cfb_copyarea`, and compile-time engine selection via `CONFIG_FB_SIS_300` and `CONFIG_FB_SIS_315`.
- Integration role: plugs into the fbdev acceleration API and dispatches to the proper engine path using `ivideo->sisvga_engine`, with software fallbacks when acceleration is unavailable.
- Behavior details: clips requested rectangles to virtual resolution, translates pseudo-palette colors for 16/32bpp fills, handles overlapping blits differently on 300 vs 315, and adjusts base addresses when Y coordinates exceed a 2048-line hardware range.
- Risks: `myrops` collapses almost all fbdev raster ops to copy/invert-like defaults rather than a full mapping; hardware command submission depends on correct `video_linelength`, `video_offset`, and `DstColor`; busy-wait sync is immediate and unconditional after each accelerated op.
- Study notes: the 315 overlap logic is a key difference from the 300 path; it compensates for hardware auto-direction failing when the code rewrites source/destination base addresses.

## `sources/bpf-next/drivers/video/fbdev/sis/sis_accel.h`
- Purpose: low-level accelerator command/register definitions and submission macros for SiS 300 and 315-family 2D engines.
- Important symbols: optional locking wrappers (`CRITBEGIN/END`), engine command bits (`BITBLT`, `TRANSPARENT_BITBLT`, `PATFG`, `SRCSYSTEM`, `X_INC`, `CLIPENABLE`), MMIO register offsets (`SRC_ADDR`, `DST_PITCH`, `COMMAND_READY`, `FIRE_TRIGGER`), queue status registers (`Q_STATUS`, `BR(16)`), and large macro families `SiS300*` / `SiS310*` for writing command parameters.
- Dependencies: requires an in-scope `ivideo` and `CmdQueLen` alias, plus MMIO access macros from `sis.h`. The macros are tightly coupled to `struct sis_video_info` fields such as `mmio_vbase`, `cmdqueuelength`, and `CommandReg`.
- Integration role: this header is the hardware-facing layer used by `sis_accel.c` to build and fire 2D commands without function-call overhead.
- ABI/binary-tooling relevance: register offsets and queue semantics encode the MMIO protocol for the SiS engines; comments document the meaning of queue/idle bits and register packing.
- Risks: macro API is stateful and side-effect heavy; callers must sequence `Setup*`, `SetupROP`, `SetupCMDFlag`, and `DoCMD` correctly; idle detection uses repeated busy loops with no timeout, so broken hardware can hang the caller.
- Study notes: the 300 and 315 engines use similar concepts but different register maps and queue semantics; understanding the distinction is necessary before modifying shared acceleration code.
