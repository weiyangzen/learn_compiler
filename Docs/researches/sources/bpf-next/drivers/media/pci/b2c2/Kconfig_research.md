# Research: sources/bpf-next/drivers/media/pci/b2c2/Kconfig

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/pci/b2c2/Kconfig`
Defines FlexCop PCI support and optional debug support for Technisat/B2C2 Air/Sky/Cable2PC cards. Important config symbols are `DVB_B2C2_FLEXCOP_PCI` and `DVB_B2C2_FLEXCOP_PCI_DEBUG`, with the latter selecting shared FlexCop debug infrastructure. Integration role is enabling the PCI transport portion of the broader FlexCop family. Study note: debugging is split into a reusable common symbol rather than local code only.
