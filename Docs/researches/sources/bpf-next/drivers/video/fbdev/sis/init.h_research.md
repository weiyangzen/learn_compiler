# Research: sources/bpf-next/drivers/video/fbdev/sis/init.h

Source group: `group-003499-55b4e6dc10b1`
Grouped report: `Docs/researches/groups/group-003499-55b4e6dc10b1_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/init.h`

- **Purpose:** Static data backbone for `init.c`. It supplies mode-number lookup tables, VGA DAC palettes, standard VGA register templates, TV/LCD/LVDS timing tables, and output-selection defaults used to translate abstract resolutions into chipset register programming.
- **Key tables:** `ModeIndex_*` arrays map `(resolution, depth)` to SiS legacy mode numbers and encode family limits directly in which arrays exist (`300_...`, `310_...`). `SiS_SModeIDTable`, `SiS_StResInfo`, and `SiS_ModeResInfo` define standard mode metadata and resolution characteristics consumed by search/mode-flag logic.
- **Register programming data:** `SiS_StandTable[]` is the central canned register set for standard VGA/text/EGA modes, holding sequencer, misc, CRTC, attribute, and graphics controller bytes. `SiS_MDA_DAC`, `SiS_CGA_DAC`, `SiS_EGA_DAC`, and `SiS_VGA_DAC` feed `SiS_LoadDAC()`.
- **Bridge/output configuration data:** `SiS_SoftSetting` and `SiS_OutputSelect` are single-byte defaults referenced through pointers in `SiS_Private`. TV timing arrays (`SiS_NTSCTiming`, `SiS_PALTiming`, `SiS_HiTV*`) and structured tables (`SiS_StPALData`, `SiS_ExtNTSCData`, `SiS_ExtHiTVData`, etc.) provide analog TV/YPbPr/HiVision geometry and blanking parameters.
- **Panel/LCD/LVDS data:** `SiS_LCD*Data`, `SiS_NoScaleData`, `SiS_LVDS*Data`, and `SiS_LVDSCRT1*Data` encode panel-specific scaling and slave-mode timing recipes for many fixed native resolutions, including panel-specific quirks noted in comments (for example 1280x768 variants, BARCO, NetVista, projector/TMDS special cases).
- **Dependencies/integration:** Includes `initdef.h`, `vgatypes.h`, `vstruct.h`, `sis.h`, `<video/sisfb.h>`, and Linux I/O/fb headers because the table element types (`struct SiS_St`, `SiS_LCDData`, `SiS_TVData`, etc.) come from those headers. `init.c` binds these tables into `SiS_Private` and indexes them dynamically by chip family, output type, and mode.
- **Risks/study notes:** This file is effectively firmware data embedded in C. Comments reveal historical patching, unsupported reuse, and device-specific overrides; correctness depends on exact indexing contracts in `init.c`. Many tables are sparsely populated with zero entries or “patch index” placeholders, so when tracing a mode you need both the selected table and the mode-to-row mapping logic from `init.c`.
