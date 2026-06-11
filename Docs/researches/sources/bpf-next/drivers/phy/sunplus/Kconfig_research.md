# Research: sources/bpf-next/drivers/phy/sunplus/Kconfig

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/sunplus/Kconfig`
- Purpose: enable Sunplus SP7021 USB2 PHY.
- Important symbols/config: `PHY_SUNPLUS_USB`.
- Dependencies: `OF`, `SOC_SP7021 || COMPILE_TEST`, selects `GENERIC_PHY`.
- Integration role: build gate for the Sunplus USB2 source.
- Risks/study notes: help text mentions charger and multiple power-down modes, matching some visible register programming.
