# Research: sources/bpf-next/drivers/net/can/esd/Makefile

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/esd/Makefile`
Kbuild definition for the esd 402 PCI driver. It links `esdacc.o` and `esd_402_pci-core.o` into the `esd_402_pci` module when `CONFIG_CAN_ESD_402_PCI` is set. Integration role is to separate the generic esdACC controller logic from the PCI-card wrapper. No runtime behavior lives here.
