# Research: sources/bpf-next/include/scsi/scsi_transport_sas.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_transport_sas.h`
Purpose: SAS transport class object model for phys, ports, and remote PHY devices exposed in sysfs. Important symbols are `enum sas_linkrate`, `struct sas_identify`, `sas_phy`, `sas_rphy`, `sas_end_device`, `sas_expander_device`, `sas_port`, `sas_phy_linkrates`, and `sas_function_template`. Dependencies are generic transport class, SAS protocol defs, mutexes, and BSG. Integration role: complements libsas by defining the transport-facing sysfs/device representation and associated LLDD callbacks for PHY control, speed changes, enclosure/bay identifiers, and SMP BSG handling. Risks/study notes: local-vs-remote object distinctions matter (`scsi_is_sas_phy_local`); many objects are reference-counted through devices and helper get/put functions; `sas_protocol_ata()` collapses both SATA and STP into ATA-relevant protocol handling.
