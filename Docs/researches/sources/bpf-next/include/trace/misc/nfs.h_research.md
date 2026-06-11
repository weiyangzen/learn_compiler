# Research: sources/bpf-next/include/trace/misc/nfs.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/misc/nfs.h`
- Purpose: shared symbolic printers and enum exports for NFS/NFSv4 tracepoints.
- Important symbols/config: massive `TRACE_DEFINE_ENUM` coverage for NFSv3/v4 status codes, stability levels, pnfs iomodes, callback ops, and session-status flags; helper macros `show_nfs_status`, `show_nfs4_status`, etc. centralize decoding.
- Dependencies/integration: used by NFS/SunRPC trace events to keep user-space decoders in sync with protocol/status namespaces.
- Risks/study notes: this file is mostly trace ABI vocabulary; because it mixes Linux errno values with protocol-specific codes, consumers must use the right printer for the event family.
