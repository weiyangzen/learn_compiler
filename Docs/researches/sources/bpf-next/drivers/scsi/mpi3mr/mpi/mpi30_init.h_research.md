# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_init.h

Source group: `group-003235-6a576da3deeb`
Grouped report: `Docs/researches/groups/group-003235-6a576da3deeb_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_init.h`

- Purpose: MPI3 SCSI I/O and task-management request/reply ABI definitions.
- Important symbols/configuration: `struct mpi3_scsi_io_request` is the command submission frame with host tag, device handle, flags, LUN, embedded/indirect CDB representation, and four SGL slots. `struct mpi3_scsi_io_reply` reports IOC status, SCSI status/state, transfer/sense counts, task tag, and EEDP/PI observation fields. `union mpi3_scsi_io_cdb_union` supports normal 32-byte CDBs, EEDP-tagged CDBs, or SGE-based external CDB storage.
- Dependencies: depends on shared MPI scatter-gather types (`struct mpi3_sge_common`, `union mpi3_sge_union`) and Linux endian types. It is the transport-layer contract likely consumed by `mpi3mr_fw.o` or equivalent request-building code.
- Integration role: this header defines the wire format for the driver’s primary I/O path and task management operations. Macros such as `MPI3_SCSIIO_FLAGS_DATADIRECTION_*`, `MPI3_SCSIIO_FLAGS_LARGE_CDB_*`, and `MPI3_SCSIIO_MSGFLAGS_METASGL_VALID` are the policy knobs request builders must set correctly for firmware interpretation.
- Risks: flag packing is dense and overlapping, so incorrect masking/shifting can silently misroute I/O semantics. Large CDB handling has three modes (`<=16`, `>16`, separate buffer`), and protection-information fields in `mpi3_scsi_io_cdb_eedp32`/reply EEDP observations add another correctness dimension. The request embeds only four SGL entries, implying chaining or alternate SGL handling must exist elsewhere.
- Study notes: focus on how request builders choose between inline CDB, separate buffer, and metadata SGL. On the reply side, `scsi_status`, `scsi_state`, `response_data`, and `ioc_status` must be interpreted together; none alone is sufficient for completion semantics.
