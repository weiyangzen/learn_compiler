# Research: sources/bpf-next/drivers/media/pci/pluto2/Kconfig

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pluto2/Kconfig`
- Purpose: Kconfig entry for the Pluto2 DVB-T PCI card driver.
- Important symbols/config: `CONFIG_DVB_PLUTO2` depends on `DVB_CORE && PCI && I2C`, selects `I2C_ALGOBIT` and `DVB_TDA1004X`.
- Dependencies/integration: matches `pluto2.c`, which bit-bangs I2C and attaches a `tda10046`.
- Risks/study notes: the help text makes explicit that transport data, not decoded video, is delivered over PCI.
