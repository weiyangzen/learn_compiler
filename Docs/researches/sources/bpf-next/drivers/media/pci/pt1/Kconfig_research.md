# Research: sources/bpf-next/drivers/media/pci/pt1/Kconfig

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pt1/Kconfig`
- Purpose: Kconfig entry for Earthsoft PT1/PT2 support.
- Important symbols/config: `CONFIG_DVB_PT1` depends on `DVB_CORE && PCI && I2C`, and auto-selects `DVB_TC90522`, `DVB_PLL`, and `MEDIA_TUNER_QM1D1B0004`.
- Dependencies/integration: matches `pt1.c`, which probes TC90522 demods and satellite/terrestrial tuner variants.
- Risks/study notes: the selected set reflects mixed satellite and terrestrial frontend composition within one card family.
