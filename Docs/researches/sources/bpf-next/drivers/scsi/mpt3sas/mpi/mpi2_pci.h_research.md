# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_pci.h

Source group: `group-003241-90d907e4c2d4`
Grouped report: `Docs/researches/groups/group-003241-90d907e4c2d4_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_pci.h`
- Purpose: PCIe/NVMe-specific adjunct definitions, mainly device-type classification and NVMe encapsulated request/reply messages.
- Important symbols/configuration: `MPI26_PCIE_DEVINFO_*` classifies attached PCIe endpoints (`PCI_SWITCH`, `NVME`, `SCSI`, direct-attach). `MPI26_NVME_ENCAPSULATED_REQUEST` carries a controller `DevHandle`, command length, error-response DMA address/length, flags, transfer length, and an inline `NVMe_Command[4]` field.
- Flag semantics: `MPI26_NVME_FLAGS_*` encodes submission queue type, error-response address space, data direction, and `MPI26_NVME_FLAGS_FORCE_ADMIN_ERR_RESP`. These bits are the main behavioral knobs for encapsulated NVMe execution.
- Dependencies: uses only the shared MPI integer types from `mpi2_type.h`; comments tie `DeviceInfo` usage back to PCIe event/config structures defined elsewhere, especially `mpi2_ioc.h`.
- Integration role: bridges mpt3sas firmware control paths to PCIe/NVMe attached devices without defining a full NVMe stack here. The PCIe event structures live in `mpi2_ioc.h`; this file provides the per-device request ABI.
- Risks: the command/body layout is compact and not self-describing beyond `EncapsulatedCommandLength` and `DataLength`, so caller/firmware agreement is critical. `Flags` must match the intended queue type and transfer direction. Error-response buffer sizing is explicit and easy to misconfigure.
- Study notes: treat this as the PCIe mirror of SAS/SATA passthrough headers: small surface area, but ABI-sensitive because it tunnels another protocol.
