# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_pci.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_sysfs_pci.c`
- **Purpose/integration:** Card-level sysfs attributes: module version/type, FPGA firmware version/type, and serial number formatting from cached `mgb4_dev` state or register `0xC4`.
- **Risks/study notes:** Pure reporting layer; useful starting point for correlating hardware/firmware/module mismatches exposed by probe.
