# Research: sources/bpf-next/drivers/vfio/pci/pds/pci_drv.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/pci_drv.c`
Purpose: PCI driver shell for PDS VFIO devices, handling probe/remove, PDS client registration, recovery notifications, and AER reset completion. Important symbols: `pds_vfio_recovery`, notifier registration/unregistration, probe/remove, and `pds_vfio_pci_aer_reset_done`. Dependencies/integration: binds to PDS core notify/client APIs and delegates device behavior to `vfio_dev.c`; recovery escalates asynchronous device events into VFIO error/reset semantics. Risks/study notes: asynchronous recovery is intentionally converted into VFIO reset/error because unsolicited migration state transitions are forbidden; notifier behavior matters for robustness under PF recovery.
