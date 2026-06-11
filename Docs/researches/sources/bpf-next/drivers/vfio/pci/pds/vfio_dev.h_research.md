# Research: sources/bpf-next/drivers/vfio/pci/pds/vfio_dev.h

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/vfio_dev.h`
Purpose: central private struct definition for the PDS VFIO driver. Important symbols: `struct pds_vfio_pci_device` with VFIO core device, save/restore files, dirty state, mutex, VF migration state, notifier, VF id, and client id. Integration role: ties together all PDS submodules. Study note: the header makes ownership boundaries clear: one mutex serializes migration/logging state across the driver.
