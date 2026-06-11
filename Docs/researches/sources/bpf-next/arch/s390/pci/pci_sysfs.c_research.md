# Research: sources/bpf-next/arch/s390/pci/pci_sysfs.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_sysfs.c`
Defines zPCI-specific sysfs/bin attributes on PCI devices, slots, and firmware. Important pieces are attribute generators for IDs/topology, `recover_store()` for one-shot remove/disable/reenable/rescan recovery, `util_string` and `report_error` binary attributes, UID uniqueness exposure, and attribute groups for device/slot/firmware; dependencies include PCI sysfs internals, `sclp_pci_report()`, and zPCI device state locking. Integration role is the primary user-visible control/inspection surface; risks are kernfs/pci_rescan_remove lock choreography in recovery, one-shot attribute removal semantics, and raw report passthrough accepting user-provided payloads. Study note: `recover` intentionally self-removes to serialize attempts.
