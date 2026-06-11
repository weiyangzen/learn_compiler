# Research: sources/bpf-next/drivers/media/pci/saa7146/Kconfig

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7146/Kconfig`
Kconfig exposes three SAA7146-based analog drivers: `VIDEO_HEXIUM_GEMINI`, `VIDEO_HEXIUM_ORION`, and `VIDEO_MXB`, each as tristate modules. The main configuration dependencies are `PCI && VIDEO_DEV && I2C`, with `VIDEO_SAA7146_VV` always selected and `VIDEO_TUNER`/subdevice autoselects added only for `VIDEO_MXB`; its integration role is build-time feature gating for the matching source files and their subdevice stack. Risks/study notes: only MXB advertises tuner/subdevice dependencies here, so board support assumptions live partly in Kconfig and partly in probe code.
