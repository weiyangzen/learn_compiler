# Research: sources/bpf-next/net/vmw_vsock/virtio_transport.c

Source group: `group-004153-87cdd7a542dd`
Grouped report: `Docs/researches/groups/group-004153-87cdd7a542dd_research.md`

## `sources/bpf-next/net/vmw_vsock/virtio_transport.c`
- Purpose: Virtio device-facing backend for vsock transport, managing virtqueues, device lifecycle, and packet submission/reception around shared virtio-vsock protocol logic.
- Important symbols/configuration:
  - Singleton device state `the_virtio_vsock` is RCU-protected and mutex-serialized; only one virtio-vsock device per guest is supported.
  - `struct virtio_vsock` owns RX/TX/EVENT virtqueues, work items, locks, queued-reply accounting, guest CID, and seqpacket feature state.
  - `virtio_transport` is a `struct virtio_transport` wrapper whose embedded `transport` is registered with the core as `VSOCK_TRANSPORT_F_G2H`.
  - Feature bit `VIRTIO_VSOCK_F_SEQPACKET` gates `seqpacket_allow`.
- Dependencies:
  - Uses virtio core APIs, `linux/virtio_vsock.h`, shared helpers from `virtio_transport_common.c`, and tap delivery helpers.
  - Depends on the core AF_VSOCK socket registry for reset-on-device-loss and packet dispatch.
- Integration role:
  - Handles device probe/remove/freeze/restore, queue fill/drain, TX fast path vs queued work path, event processing, and handing received protocol packets to `virtio_transport_recv_pkt()`.
  - Force-feeds `NULL` netns into RX dispatch, explicitly treating virtio transport as global-only today.
- Risks:
  - Concurrency is layered: RCU for global device pointer, per-queue mutexes, workqueue serialization, and reply backpressure via `queued_replies`.
  - Reset/removal paths must stop work, reset the device, detach unused buffers, flush queued work, and only then free state.
  - Fast-path TX uses `mutex_trylock()` inside RCU and falls back to queueing; ordering assumptions matter for preserving packet order.
- Study notes:
  - Device plumbing lives here; protocol/credit/state-machine logic mostly lives in `virtio_transport_common.c`.
  - RX throttling on queued replies is a key design detail: it prevents consuming requests when there is no capacity to send mandatory replies.
