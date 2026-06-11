# Research: sources/bpf-next/net/vmw_vsock/vmci_transport_notify.h

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/vmw_vsock/vmci_transport_notify.h`
- Purpose: shared notification interface/header for VMCI vsock notify implementations.
- Important symbols/config: defines `VSOCK_OPTIMIZATION_WAITING_NOTIFY`, optional `VSOCK_OPTIMIZATION_FLOW_CONTROL`, `VMCI_TRANSPORT_MAX_DGRAM_RESENDS`, per-call scratch structs `vmci_transport_recv_notify_data` and `vmci_transport_send_notify_data`, and the callback vtable `struct vmci_transport_notify_ops`.
- Dependencies: includes VMCI kernel headers plus `vmci_transport.h`; consumers depend on `struct sock`, `struct vsock_sock`, `struct vmci_transport_packet`, and `sockaddr_vm`.
- Integration role: abstracts notification strategy selection; exports both `vmci_transport_notify_pkt_ops` and `vmci_transport_notify_pkt_q_state_ops`.
- Risks: compile-time protocol knobs change ABI/behavior expectations between endpoints; the exported ops table contract is broad, so partial implementations must still satisfy socket lifecycle expectations.
- Study notes: this header is the best map for how recv/send/poll hooks are sequenced in the transport.
