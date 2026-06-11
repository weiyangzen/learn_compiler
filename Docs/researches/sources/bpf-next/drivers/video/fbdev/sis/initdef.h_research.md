# Research: sources/bpf-next/drivers/video/fbdev/sis/initdef.h

Source group: `group-003500-74ad07814b7c`
Grouped report: `Docs/researches/groups/group-003500-74ad07814b7c_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/initdef.h`
- Purpose: central constant/macro catalog for mode setting and bridge initialization in `init.c`/`init301.c`.
- Important symbols: chip-family tests (`IS_SIS650740660`, `IS_SIS661741660760`), video-bridge type masks (`VB_SIS301`, `VB_SISLVDS`, `VB_SIS30xBLV`), runtime output flags (`SetCRT2ToLCD`, `SetCRT2ToTV`, `SetCRT2ToLCDA`), mode flags (`DoubleScanMode`, `InterlaceMode`, `HaveWideTiming`), TV mode flags (`TVSetPAL`, `TVSetYPbPr750p`, aspect flags), panel ID enums (`Panel_*`), resolution-table indices (`SIS_RI_*`), VCLK indices, BIOS table offsets.
- Configuration/ABI relevance: many bit assignments document register layouts for CR32/35/37/38/39/79/7C/7E and BIOS ROM pointer tables; these values are effectively the contract between driver logic and firmware/hardware tables.
- Dependencies: macro predicates assume a live `SiS_Pr` and, for `SISGETROMW`, a `ROMAddr` byte array in scope; the file is not standalone.
- Integration role: all later code uses these names instead of magic numbers when interpreting bridge type, TV standard, LCD panel type, BIOS layout, and timing-table indices.
- Risks: several flags intentionally alias the same bits in different contexts (`SetDispDevSwitch`/`SetCRT2ToYPbPr525750`, `HotKeySwitch`/`SetCRT2ToLCDA`), so misuse across code paths is easy; comments note some definitions are BIOS- or series-specific.
- Study notes: treat this file as the semantic map for SiS register fields and ROM table structure; when reading implementation code, resolve cryptic bit tests back to these names first.
