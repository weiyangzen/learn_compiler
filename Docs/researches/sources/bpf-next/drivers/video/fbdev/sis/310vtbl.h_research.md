# Research: sources/bpf-next/drivers/video/fbdev/sis/310vtbl.h

Source group: `group-003498-f78286380600`
Grouped report: `Docs/researches/groups/group-003498-f78286380600_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/310vtbl.h`
- Purpose: equivalent timing/register database for newer SiS 315/330/340-family hardware, with broader mode coverage and more output variants than the 300-series tables.
- Important symbols/config:
  - Core mode tables: `SiS310_EModeIDTable[]`, `SiS310_RefIndex[]`, `SiS310_CRT1Table[]`.
  - Clock tables: multiple `SiS310_MCLKData_*[]` variants for different chip families, `SiS310_VCLKData[]`, `SiS310_VBVCLKData[]`, `SiS310_SR15[]`.
  - Output/panel data: `SiS310_PanelDelayTbl[]`, `SiS310_PanelDelayTblLVDS[]`, `SiS310_*LCD*Data[]`, Chrontel TV/LVDS tables, and TV register/VCLK arrays for NTSC/PAL/PAL-M/PAL-N variants.
- Dependencies: same pattern as `300vtbl.h`; the file relies on struct definitions and mode-selection logic elsewhere in the SiS driver.
- Integration role: chipset-specific data source for mode programming on 310-class hardware, especially where the init code must pick exact timing/PLL/bridge values by mode, refresh, panel, and TV standard.
- Risks:
  - Even more table branching than the 300-series version; wrong table selection would program plausible but incorrect hardware state.
  - Some comments explicitly note known-wrong values that are tolerated because the driver patches or compensates elsewhere.
  - Several custom/temporary slots (`custom`, `TEMP`, runtime-filled entries) imply the tables are not purely immutable constants in effective behavior.
- Study notes: compared with `300vtbl.h`, this file adds more widescreen modes, more chip-specific MCLK sets, and richer TV-standard handling. The key study task is mapping which init path selects which table family.
