# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_ioc.h

Source group: `group-003236-c4e91708a75d`
Grouped report: `Docs/researches/groups/group-003236-c4e91708a75d_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_ioc.h`
- Purpose: MPI3 control-plane wire definitions for IOC bring-up, facts discovery, queue lifecycle, eventing, persistent event log (PEL), component image download/upload, and generic IO unit control.
- Important symbols/config: `struct mpi3_ioc_init_request`, `mpi3_ioc_facts_request/data`, request/reply queue create/delete structs, `mpi3_event_notification_request/reply`, `mpi3_pel_*` request/reply variants, `mpi3_ci_download/upload_*`, `mpi3_iounit_control_*`. The macros encode message flags, capability bits, event IDs, IOC exception/status meaning, PEL actions/status, CI activation state, and IO unit control opcodes plus parameter slot indexes.
- Dependencies: relies on `union mpi3_version_union`, `union mpi3_sge_union`, and `struct mpi3_comp_image_version` from other MPI headers. All fields use little-endian kernel types (`__le16/__le32/__le64`), so callers must translate explicitly.
- Integration role: this is the message ABI consumed by the `mpi3mr` driver when initializing the controller, reading capabilities, posting event subscriptions, reacting to diag-buffer events, running PEL operations, and performing firmware image management.
- Risks: layout is firmware-ABI-sensitive and uses many reserved/padding fields and flexible-array event payloads; consumers must validate counts like `num_entries`, `event_data_length`, and action-specific parameter indexes carefully. The IO unit control API is intentionally generic, so misuse of `param8/16/32/64` slot macros is easy.
- Study notes: start with `mpi3_ioc_init_request` and `mpi3_ioc_facts_data` to understand bring-up, then `mpi3_event_notification_reply` plus the event data structs to map async firmware events, then `mpi3_pel_*` and `mpi3_ci_*` for management/application paths.
