# Research: sources/bpf-next/include/linux/libata.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/libata.h`
Massive top-level libata contract header covering quirks, flags, timeouts, ATA/SATA link and power-management policies, core data structures (`ata_host`, `ata_port`, `ata_link`, `ata_device`, `ata_queued_cmd`, `ata_port_operations`), helper macros/iterators, and declarations for core/SATA/SFF/BMDMA/ACPI/EH/PCI support. It depends on ATA protocol headers, SCSI host integration, DMA/scatterlist, ACPI, async work, and many config-specific transport layers.

Integration role is the central abstraction boundary between libata core and low-level ATA controller drivers: low-level drivers populate `ata_port_operations`, libata drives error handling, command issuance, transport policy, and SCSI translation. Risk is high due to dense flag/state machines (`pflags`, EH actions, QC flags), config-dependent API surfaces, and many protocol-specific invariants; study the core structs plus iteration/helpers (`ata_for_each_link/dev`, `ata_qc_from_tag`, power-management/quirk flags) before implementations.
