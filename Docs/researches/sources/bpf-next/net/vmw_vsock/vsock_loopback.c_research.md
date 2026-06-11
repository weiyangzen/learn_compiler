# Research: sources/bpf-next/net/vmw_vsock/vsock_loopback.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/vmw_vsock/vsock_loopback.c`
- Purpose: loopback vsock transport that routes packets locally using `virtio_transport_common` APIs.
- Important symbols: global `the_vsock_loopback`, transport descriptor `loopback_transport`, worker `vsock_loopback_work()`, and module init/exit functions.
- Dependencies: virtio-vsock transport helpers (`virtio_transport_*`, `virtio_vsock_skb_queue_*`), workqueues, skb queues, and `vsock_core_register()/unregister()`.
- Integration role: advertises local CID `VMADDR_CID_LOCAL`, queues outbound skbs, then asynchronously feeds them back through `virtio_transport_recv_pkt()` after TAP delivery and sent-byte accounting.
- Risks: packet processing is serialized through one workqueue/queue pair; backlog or shutdown ordering bugs would affect local-only communication. `seqpacket` is gated by `vsock_net_mode_global(vsk)`.
- Study notes: this is a thin transport adapter; most semantics come from the shared virtio transport implementation referenced through the function table.
