# Research: sources/bpf-next/drivers/soc/bcm/Kconfig

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/bcm/Kconfig`
- Purpose: Broadcom SoC submenu root for STB support.
- Important symbols/configuration: `SOC_BRCMSTB` selects `SOC_BUS` and gates inclusion of `drivers/soc/bcm/brcmstb/Kconfig`.
- Dependencies: `ARCH_BRCMSTB`, `BMIPS_GENERIC`, or `COMPILE_TEST`.
- Integration role: top-level enable for the Broadcom STB subtree in this subset.
- Risks/study notes: on its own this option mostly enables support code; feature-specific settings live in the nested submenu.
