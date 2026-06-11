# Research: sources/bpf-next/drivers/media/pci/saa7164/Kconfig

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/Kconfig`
Declares `VIDEO_SAA7164` as a tristate PCIe multimedia driver requiring `DVB_CORE`, `VIDEO_DEV`, `PCI`, and `I2C`. It selects `I2C_ALGOBIT`, `FW_LOADER`, `VIDEO_TUNER`, `VIDEO_TVEEPROM`, and several demod/tuner helpers under `MEDIA_SUBDRV_AUTOSELECT`; its integration role is enabling the single multi-object `saa7164` module and its firmware/subdevice stack. Study note: build-time dependencies show this driver spans both analog and digital paths.
