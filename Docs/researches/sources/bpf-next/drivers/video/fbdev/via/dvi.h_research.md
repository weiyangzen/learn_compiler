# Research: sources/bpf-next/drivers/video/fbdev/via/dvi.h

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/dvi.h`
- Purpose: Public DVI/TMDS constants and function declarations for the VIA driver.
- Important symbols/configuration: VT1632 device ID constants, panel ID macros, EDID version macros, connector type flags, and exported function prototypes for sense/enable/disable/mode setup.
- Dependencies: Consumed by `global.h` and DVI-related implementation files.
- Integration role: Declares the DVI-side interface used by the higher-level VIA modesetting logic.
- Risks: Mostly macro-based API; some naming is inconsistent/typo-prone (`GET_DVI_SZIE_BY_HW_STRAPPING`).
- Study notes: The file is mainly a symbol index for understanding `dvi.c`.
