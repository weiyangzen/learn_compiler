# Research: sources/bpf-next/drivers/media/pci/smipcie/Kconfig

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/smipcie/Kconfig`
- Purpose: kernel build option for the SMI PCIe DVB driver.
- Important symbols/configuration:
  - `config DVB_SMIPCIE` is a tristate gated on `DVB_CORE`, `PCI`, `I2C`, and `RC_CORE`.
  - Auto-selects demod/tuner dependencies when `MEDIA_SUBDRV_AUTOSELECT` is enabled: `DVB_M88DS3103`, `DVB_SI2168`, `DVB_TS2020`, `MEDIA_TUNER_M88RS6000T`, `MEDIA_TUNER_SI2157`.
  - Selects `I2C_ALGOBIT`, matching the software bit-banged I2C implementation in the driver.
- Integration role:
  - Declares supported boards: DVBSky S950 V3, S952 V3, T9580 V3.
- Study notes:
  - This file shows the driver depends on RC support and external frontend drivers, which matches the source layout.
