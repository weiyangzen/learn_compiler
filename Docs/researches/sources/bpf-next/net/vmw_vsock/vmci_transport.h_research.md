# Research: sources/bpf-next/net/vmw_vsock/vmci_transport.h

Source group: `group-004153-87cdd7a542dd`
Grouped report: `Docs/researches/groups/group-004153-87cdd7a542dd_research.md`

## `sources/bpf-next/net/vmw_vsock/vmci_transport.h`
- Purpose: Public transport-local definitions for the VMCI backend: packet formats, protocol-version constants, notify-state structs, and per-socket transport state layout.
- Important symbols/configuration:
  - Protocol constants: `VMCI_TRANSPORT_PACKET_VERSION`, control resource IDs, `VSOCK_PROTO_INVALID`, `VSOCK_PROTO_PKT_ON_NOTIFY`, `VSOCK_PROTO_ALL_SUPPORTED`.
  - `enum vmci_transport_packet_type` defines the on-wire control message taxonomy, including legacy and version-negotiated request/negotiate forms.
  - `struct vmci_transport_packet` is the stream control-plane ABI on top of `struct vmci_datagram`.
  - `union vmci_transport_notify` and `const struct vmci_transport_notify_ops *notify_ops` support pluggable notify protocol behavior.
  - `vmci_trans(_vsk)` is the key cast macro from generic `vsk->trans` to VMCI-private state.
- Dependencies:
  - Pulls in VMCI kernel headers, `net/vsock_addr.h`, and `net/af_vsock.h`.
  - Declares helper functions implemented in `vmci_transport.c` and used by notify code.
- Integration role:
  - Acts as the boundary between generic AF_VSOCK core and VMCI-specific implementation/notify submodules.
  - Encodes the structures whose fields are manipulated throughout `vmci_transport.c`.
- Risks:
  - Header-defined packet layout is effectively transport ABI; field changes would break peer compatibility.
  - `struct vmci_transport` stores a raw `struct sock *` plus a protecting spinlock, so misuse outside its locking rules is dangerous.
- Study notes:
  - Read this first when studying `vmci_transport.c`; it defines the vocabulary for packet types, negotiation, and per-socket state.
  - The distinction between control packets here and raw datagram payloads is central: stream sockets use this packet ABI, datagrams do not.
