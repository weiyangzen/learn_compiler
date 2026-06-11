# Research: sources/bpf-next/include/trace/events/ib_umad.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/ib_umad.h`
- Purpose: traces user MAD read/write paths, combining userspace UMAD header metadata with embedded MAD header contents.
- Important symbols: shared `ib_umad_template` reused by `ib_umad_write`, `ib_umad_read_recv`, and `ib_umad_read_send`; fields include routing/QP/QKey/GID plus MAD method/status/attr/TID.
- Dependencies/integration: depends on `struct ib_umad_file`, `ib_user_mad_hdr`, and `ib_mad_hdr`; prints many network-order values via `beXX_to_cpu`.
- Risk/study note: field `retires` mirrors `retries` from `umad_hdr`; consumers should read it as retry count despite the typo in the trace schema.
