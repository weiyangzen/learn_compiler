# Research: sources/bpf-next/drivers/media/pci/ngene/Kconfig

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/ngene/Kconfig`
- Purpose: Kconfig entry for the Micronas nGene PCIe DVB bridge driver.
- Important symbols/config: `CONFIG_DVB_NGENE` is tristate, depends on `DVB_CORE && PCI && I2C`, and auto-selects a large set of frontend/tuner/LNB/CI helper drivers when `MEDIA_SUBDRV_AUTOSELECT` is enabled.
- Dependencies/integration: the selected symbols match the attachment logic in `ngene-cards.c` and the CI path using `cxd2099`.
- Risks/study notes: autoselection breadth reflects how many board variants are multiplexed behind one bridge driver; missing a selected subdriver would break probe-time attach paths.
