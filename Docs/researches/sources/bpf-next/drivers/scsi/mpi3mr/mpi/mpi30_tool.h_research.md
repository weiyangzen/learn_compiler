# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_tool.h

Source group: `group-003236-c4e91708a75d`
Grouped report: `Docs/researches/groups/group-003236-c4e91708a75d_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi/mpi30_tool.h`
- Purpose: MPI3 toolbox/diagnostic buffer wire definitions.
- Important symbols/config: diag buffer types `TRACE` and `FW`, actions `RELEASE/PAUSE/RESUME/CLEAR`, `MPI3_DIAG_BUFFER_POST_MSGFLAGS_SEGMENTED`, and the request structs `mpi3_diag_buffer_post_request` / `mpi3_diag_buffer_manage_request`.
- Dependencies: standalone MPI request layouts, but they rely on common function codes from `mpi30_transport.h`.
- Integration role: directly consumed by host diagnostic buffer allocation/post/release code in `mpi3mr_app.c`.
- Risks: the manage request operates only on type/action, so the driver must keep local buffer-state bookkeeping consistent with firmware state transitions.
- Study notes: this header is small but important because it is the wire contract behind the driver’s trace/FW host diagnostic buffer subsystem.
