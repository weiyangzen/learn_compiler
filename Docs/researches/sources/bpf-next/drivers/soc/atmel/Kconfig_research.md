# Research: sources/bpf-next/drivers/soc/atmel/Kconfig

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/atmel/Kconfig`
- Purpose: Atmel/Microchip SoC submenu entries for SoC ID and SFR support.
- Important symbols/configuration: `AT91_SOC_ID` enables SoC bus registration; `AT91_SOC_SFR` enables the SFR/NVMEM driver.
- Dependencies: `ARCH_AT91` or `COMPILE_TEST`; `AT91_SOC_ID` defaults on for `ARCH_AT91`.
- Integration role: configuration gates for the two Atmel source files in this subset.
- Risks/study notes: `AT91_SOC_ID` is `bool`, so SoC ID support is always built-in when enabled.
