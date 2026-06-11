# Research: sources/bpf-next/drivers/video/fbdev/sis/300vtbl.h

Source group: `group-003498-f78286380600`
Grouped report: `Docs/researches/groups/group-003498-f78286380600_research.md`

## `sources/bpf-next/drivers/video/fbdev/sis/300vtbl.h`
- Purpose: static mode-setting and timing tables for SiS 300-series hardware. The file is data, not control flow: it encodes mode IDs, CRT timings, memory/video clocks, panel delays, LVDS/TV bridge parameters, and special-case panel/TV data.
- Important symbols/config:
  - Mode lookup/data tables: `SiS300_EModeIDTable[]`, `SiS300_RefIndex[]`, `SiS300_VBModeIDTable[]`, `SiS300_CRT1Table[]`.
  - Clock data: `SiS300_MCLKData_*[]`, `SiS300_VCLKData[]`, `SiS300_SR15[]`.
  - Panel/video bridge data: `SiS300_PanelDelayTbl[]`, `SiS300_*LCD*Data[]`, `SiS300_CRT2Part2_*[]`, `SiS300_LVDS*[]`, `SiS300_CHTV*[]`.
  - Tables are sentinel-terminated in several places (`0xff` / `0xffff` rows), implying linear search by the implementation.
- Dependencies: opaque struct types such as `SiS_Ext`, `SiS_Ext2`, `SiS_CRT1Table`, `SiS_VCLKData`, `SiS_LCDData`, etc., which must be defined in the SiS driver sources that include this header.
- Integration role: likely included by SiS initialization code to translate requested modes/output types into raw register values for CRT1, CRT2/video bridge, LVDS, TV encoder, and clock generators.
- Risks:
  - Heavy use of magic constants; correctness depends on exact table indexing and matching against chipset/output type.
  - Comments already mark some values as corrected, invalid, fake, or `TODO`, so this is maintenance-sensitive hardware knowledge rather than self-verifying data.
  - Because it is a header of large static objects, inclusion strategy affects object size/duplication if used carelessly.
- Study notes: read it as a hardware database. Start with `EModeIDTable`/`RefIndex`/`CRT1Table` relationships, then follow specialized branches for LVDS and Chrontel/TV outputs.
