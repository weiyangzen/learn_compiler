# Research: sources/bpf-next/fs/nfs_common/localio_trace.h

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs_common/localio_trace.h`
- Purpose: Tracepoint declarations for LOCALIO client enable/disable events.
- Important symbols/configuration: Defines `TRACE_SYSTEM nfs_localio`, event class `nfs_local_client_event`, and concrete events `nfs_localio_enable_client` / `nfs_localio_disable_client`; fields recorded are server hostname and NFS protocol version.
- Dependencies/integration: Included by `nfslocalio.c` for tracing and by `localio_trace.c` for definition emission; depends on generic trace infrastructure and misc trace type helpers.
- Risks/study notes: Only client-level state transitions are traced here; file-level LOCALIO open/close paths are not. `TRACE_INCLUDE_PATH .` means the build directory/include path setup matters.
