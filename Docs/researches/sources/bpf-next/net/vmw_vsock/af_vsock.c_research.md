# Research: sources/bpf-next/net/vmw_vsock/af_vsock.c

Source group: `group-004153-87cdd7a542dd`
Grouped report: `Docs/researches/groups/group-004153-87cdd7a542dd_research.md`

## `sources/bpf-next/net/vmw_vsock/af_vsock.c`
- Purpose: Main AF_VSOCK protocol-family implementation. It owns socket lifecycle, bind/connect/listen/accept/send/recv/poll/ioctl behavior, global bound/connected lookup tables, transport assignment, misc device ioctl, and per-netns sysctls.
- Important symbols/configuration:
  - `struct proto vsock_proto` defines the protocol instance; BPF can replace `sk_prot` via `.psock_update_sk_prot`.
  - Global transport pointers `transport_h2g`, `transport_g2h`, `transport_dgram`, `transport_local` are serialized by `vsock_register_mutex`.
  - Addressing/lookup tables: `vsock_bind_table`, `vsock_connected_table`, `vsock_table_lock`, plus helpers like `vsock_find_bound_socket_net()` and `vsock_find_connected_socket_net()`.
  - Socket state model reuses TCP states (`TCP_CLOSE`, `TCP_SYN_SENT`, `TCP_ESTABLISHED`, `TCP_CLOSING`, `TCP_LISTEN`).
  - Namespace controls: `/proc/sys/net/vsock/ns_mode`, `child_ns_mode`, and `g2h_fallback`.
- Dependencies:
  - Relies on `net/af_vsock.h` types/APIs, `struct vsock_transport` callbacks, per-netns vsock state in `net->vsock`, and optional BPF hooks.
  - Integrates with transport modules through `vsock_core_register()` / `vsock_core_unregister()` and per-socket `vsk->transport`.
- Integration role:
  - This is the dispatch layer between userspace socket syscalls and whichever transport is appropriate for a peer CID.
  - It exports core helpers used by transports: socket table operations, pending/accept queue helpers, connected-socket iteration, transport registration, and recv/send wrappers.
- Risks:
  - Concurrency is subtle: bound/connected tables use `vsock_table_lock`, sockets use `lock_sock()`, and pending/accept cleanup relies on refcount discipline.
  - `vsock_assign_transport()` can reassign an already-bound socket during connect, so transport `release()`/`destruct()` must leave socket state consistent.
  - Namespace behavior is security-relevant: local/global mode affects CID visibility and isolation; transports without namespace context fall back to global treatment.
  - Connect timeout and pending-connection cleanup use delayed work; incorrect refcount handling would become UAF/leak territory.
- Study notes:
  - Read in layers: global tables and lookup, socket creation/release, bind/connect/listen/accept flow, send/recv flow, then sysctl/device/registration code.
  - The long top comment is operational design documentation and matches the actual queue/refcount model closely.
  - DGRAM support is transport-pluggable but much thinner; stream/seqpacket paths are the primary complexity center.
