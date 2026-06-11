# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_sas.h

Source group: `group-003241-90d907e4c2d4`
Grouped report: `Docs/researches/groups/group-003241-90d907e4c2d4_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2_sas.h`
- Purpose: SAS/SATA passthrough and legacy SAS IO-unit control definitions, plus shared SAS status/device-info bitfields.
- Important symbols/configuration: `MPI2_SASSTATUS_*` is the main completion/error vocabulary for SAS passthrough replies. `MPI2_SAS_DEVICE_INFO_*` encodes endpoint/expander/initiator/target roles for configuration pages and SAS status events. The core message types are `MPI2_SMP_PASSTHROUGH_*`, `MPI2_SATA_PASSTHROUGH_*`, and `MPI2_SAS_IOUNIT_CONTROL_*`.
- SGE/version handling: `MPI2_SATA_PT_SGE_UNION` explicitly supports multiple MPI SGE formats, including MPI 2.0 simple/chain and MPI 2.5 IEEE64 chain entries. Comments repeatedly note when `SGLFlags` are valid only on MPI 2.0 and reserved on MPI 2.5.
- Integration role: provides the management and diagnostic path for direct SAS/SATA transactions. The SAS IO-unit control message is the pre-MPI2.6 form of the more general `MPI26_IOUNIT_CONTROL_*` defined in `mpi2_ioc.h`.
- Dependencies: relies on numerous SGE unions/types defined outside this file and on the shared endian integer types. Comments reference generic SGL flag definitions from `mpi2.h`.
- Risks: version-specific behavior is easy to miss: `MPI2_SAS_OP_TRANSMIT_PORT_SELECT_SIGNAL` is MPI 2.0 only, and the whole `SAS_IOUNIT_CONTROL` interface is replaced in MPI 2.6. SATA passthrough flag combinations (`DMA`, `PIO`, `FPDMA`, read/write) are mutually meaningful and likely firmware-sensitive. The unionized SGE field makes struct interpretation dependent on negotiated MPI generation.
- Study notes: compare this file against `mpi2_ioc.h` and `mpi2_pci.h` to see the protocol family split: SAS/SATA tunneling here, PCIe/NVMe tunneling there, common controller/event scaffolding in IOC.
