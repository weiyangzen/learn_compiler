# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_tool.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_tool.h`
- Purpose: toolbox/maintenance ABI for flash cleaning, memory moves, diagnostic uploads, ISTWI access, FC management, beacon control, and diagnostic buffer post/release.
- Important symbols: tool selector constants (`MPI_TOOLBOX_*`), generic `MSG_TOOLBOX_REPLY`, tool-specific request structs, `DIAG_DATA_UPLOAD_HEADER`, FC management action-info union, beacon flags, and diagnostic buffer type constants.
- Dependencies: uses common scalar types, `MPI_POINTER`, and scatter-gather types. Tool replies report generic `IOCStatus`/`IOCLogInfo` just like other MPI paths.
- Integration role: maintenance and service interface rather than normal I/O path. It exposes firmware housekeeping and debug capabilities that other headers only reference indirectly via capabilities bits such as diagnostic trace/snapshot/extended buffer support.
- Risks: several tools operate on persistent storage (`FLASH`, `BOOTLOADER`, manufacturing pages), so incorrect flag use is destructive. Like other headers, many requests are thin envelopes around opaque payloads carried by SGEs.
- Study notes: `MSG_DIAG_BUFFER_POST_REQUEST` and `MSG_DIAG_RELEASE_REQUEST` look especially relevant to host-side tracing support. FC management uses a tagged union pattern where `Action` selects the valid `ActionInfo` view.
