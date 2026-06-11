# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_sas.h

Source group: `group-003236-c4e91708a75d`
Grouped report: `Docs/researches/groups/group-003236-c4e91708a75d_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_sas.h`
- Purpose: SAS-specific MPI3 definitions for device-info bitfields and SMP passthrough messages.
- Important symbols/config: `MPI3_SAS_DEVICE_INFO_*` capability/type bits, `struct mpi3_smp_passthrough_request`, and `struct mpi3_smp_passthrough_reply`.
- Dependencies: request SGEs use `struct mpi3_sge_common` from `mpi30_transport.h`; fields are little-endian wire values.
- Integration role: supports SAS discovery/transport interpretation and direct SMP passthrough from the driver or BSG path.
- Risks: SMP passthrough only exposes one request SGE and one response SGE in-struct, so large or fragmented payload handling must be normalized by the caller before posting.
- Study notes: the `DEVICE_INFO_*` masks are the key bridge from firmware-reported device pages to higher-level “end device vs expander / initiator vs target” logic.
