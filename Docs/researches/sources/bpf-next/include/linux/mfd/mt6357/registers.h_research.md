# Research: sources/bpf-next/include/linux/mfd/mt6357/registers.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6357/registers.h`
Purpose: exhaustive register address map for the MediaTek MT6357 PMIC. This file is pure data: no structs, helpers, or bitfield masks, just symbolic offsets.

Important symbols/configuration: names are grouped by hardware block and page-like address ranges. Common patterns are `*_SET`/`*_CLR` shadow write registers, `*_DSN_ID`/`*_REV0` identification registers, and `*_ELR*`/`*_DBG*` diagnostics. Major functional regions visible here include GPIO, RTC, charger, battery monitor/FGADC, AUXADC, buck regulators, LDO regulators, audio, and accessory detection.

Dependencies/integration role: downstream MFD, regulator, RTC, charger, ADC, and audio drivers depend on these offsets as their register ABI. This header is the single source of truth for raw MT6357 register locations.

Risks: the file is large and manually maintained, so off-by-one-page or wrong-family reuse is an obvious hazard. Because there are no masks or access semantics here, callers must know field layouts elsewhere. Similar names across adjacent blocks (`TOP_*`, `SCK_TOP_*`, `PSC_TOP_*`, `LDO_*`) make variant mixups easy.

Study notes: the layout is visibly block-oriented. RTC starts around `0x580`, AUXADC around `0x1000`, buck regulators around `0x1400`, LDOs around `0x1880`, and audio around `0x2080`. Treat it as a hardware memory map, not as a behavioral description.
