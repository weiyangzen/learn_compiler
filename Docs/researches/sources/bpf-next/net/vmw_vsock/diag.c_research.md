# Research: sources/bpf-next/net/vmw_vsock/diag.c

Source group: `group-004153-87cdd7a542dd`
Grouped report: `Docs/researches/groups/group-004153-87cdd7a542dd_research.md`

## `sources/bpf-next/net/vmw_vsock/diag.c`
- Purpose: `sock_diag(7)`/netlink dump support for AF_VSOCK sockets.
- Important symbols:
  - `sk_diag_fill()` serializes one socket into `struct vsock_diag_msg`.
  - `vsock_diag_dump()` walks both `vsock_bind_table` and `vsock_connected_table`, with callback resume state stored in `cb->args`.
  - `vsock_diag_handler` registers family `AF_VSOCK` with dump-only support.
- Dependencies:
  - Requires the core global tables and helpers from `af_vsock.c`, plus `linux/vm_sockets_diag.h` message formats and generic sock_diag/netlink infrastructure.
- Integration role:
  - Exposes live AF_VSOCK socket state to userspace tooling without transport-specific parsing.
  - Avoids `sk_lock` during serialization because lock ordering forbids taking it under `vsock_table_lock`.
- Risks:
  - Snapshot consistency is best-effort; fields are read locklessly while only table membership/lifetime is protected.
  - Connected sockets still present in the bound table are skipped in the second pass, so table semantics must stay aligned with core behavior.
- Study notes:
  - Good entry point for understanding how the core tables represent socket visibility.
  - Namespace filtering is strict here: only sockets in the querying netns are reported.
