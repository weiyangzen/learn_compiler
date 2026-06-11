# Research: sources/bpf-next/drivers/media/pci/netup_unidvb/Kconfig

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/netup_unidvb/Kconfig`
- **Purpose/integration:** Kconfig entry for NetUP Universal DVB cards. Declares PCI/DVB/V4L2/I2C/SPI dependencies and selects the expected frontend/tuner/LNB helper drivers plus videobuf2 backends.
- **Risks/study notes:** The selects show this driver depends on multiple Sony/NetUP-related frontend components and CI support, but only the top-level config is visible here.
