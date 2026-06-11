# Research: sources/bpf-next/drivers/vfio/pci/pds/Makefile

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/Makefile`
Purpose: links the PDS VFIO driver from multiple source files. Important configuration: `pds-vfio-pci-y := cmds.o dirty.o lm.o pci_drv.o vfio_dev.o`. Integration role: shows the subsystem split between admin commands, dirty logging, migration-file handling, PCI probe/events, and VFIO state/device ops. Study note: file split maps closely to responsibility boundaries.
