# Research: sources/bpf-next/drivers/mmc/host/sdhci-esdhc.h

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-esdhc.h`
- Purpose: Shared Freescale/NXP eSDHC register/quirk definitions used by both OF/platform drivers.
- Important symbols/configuration: `ESDHC_DEFAULT_QUIRKS` is the baseline SDHCI quirk bundle. The header defines nonstandard register offsets and bitfields such as `ESDHC_PRSSTAT`, `ESDHC_SYSTEM_CONTROL`, tuning block registers, DLL config/status registers, and DMA system control bits.
- Dependencies: Assumes inclusion from eSDHC-family drivers alongside SDHCI definitions.
- Integration role: Common ABI/header contract for eSDHC-specific register programming in `sdhci-esdhc-imx.c` and `sdhci-esdhc-mcf.c`.
- Risks: Many downstream behaviors depend on these constants matching silicon documentation exactly; wrong masks here would corrupt all users.
- Study notes: Useful as a glossary while reading the i.MX and ColdFire drivers; it contains no logic, only shared hardware vocabulary.
