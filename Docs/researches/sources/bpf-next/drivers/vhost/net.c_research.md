# Research: sources/bpf-next/drivers/vhost/net.c

Source group: `group-003473-a6a6bf6f05f7`
Grouped report: `Docs/researches/groups/group-003473-a6a6bf6f05f7_research.md`

## `sources/bpf-next/drivers/vhost/net.c`
- Purpose: host-kernel virtio-net backend for `/dev/vhost-net`, implementing TX/RX datapaths on top of generic `vhost_dev`/`vhost_virtqueue` plus socket, tap, tun, and XDP integration.
- Important symbols/config:
  - `experimental_zcopytx` module param gates TX zerocopy; `vhost_net_zcopy_mask` enables per-VQ zerocopy support.
  - `VHOST_NET_WEIGHT`, `VHOST_NET_PKT_WEIGHT`, `VHOST_MAX_PEND`, `VHOST_GOODCOPY_LEN`, `VHOST_NET_BATCH` tune fairness, batching, and zerocopy thresholds.
  - `struct vhost_net`, `struct vhost_net_virtqueue`, and `struct vhost_net_ubuf_ref` hold per-device state, per-VQ batching/zerocopy state, and outstanding ubuf lifetime tracking.
  - `vhost_net_bits[]` and `VHOST_NET_BACKEND_FEATURES` define guest/backend ABI surface.
- Dependencies/integration:
  - Built on generic helpers from local `vhost.h`/`vhost.c`: `vhost_dev_init`, `vhost_get_vq_desc_n`, `vhost_add_used_and_signal_n`, `vhost_vring_ioctl`, `vhost_chr_*`.
  - Talks to AF_PACKET raw sockets, tun/tap backends, ptr rings, `sendmsg`/`recvmsg`, and XDP frame batching.
  - Device lifecycle is via miscdevice `vhost-net`, `open`/`release`, `VHOST_SET_OWNER`, `VHOST_NET_SET_BACKEND`, feature ioctls, and backend feature ioctls.
- Integration role:
  - TX path chooses between `handle_tx_copy()` and `handle_tx_zerocopy()`, supports XDP batch send for unlimited sndbuf sockets, and uses `vhost_discard_vq_desc()` rollback on retryable send failures.
  - RX path fetches socket/tap payloads, allocates guest buffers via `get_rx_bufs()`, optionally synthesizes or patches virtio headers, and writes used entries in batches.
  - Busy-poll support (`vhost_net_busy_poll*`) couples RX/TX VQs to reduce wakeups/latency.
- Risks/study notes:
  - Locking is layered across `dev.mutex`, `vq->mutex`, poll/workqueue context, and RCU-based zerocopy callbacks; follow `vhost_net_set_backend()`, `vhost_net_flush()`, and `vhost_zerocopy_complete()` carefully.
  - Zerocopy completion overloads `vq->heads[i].len` with internal DMA state; this is subtle and TX-only.
  - RX supports both socket queue and tap ptr-ring/XDP sources; study `peek_head_len()`, `vhost_net_buf_*()`, and `sock_hlen`/`vhost_hlen` handling together.
  - Error paths rely on descriptor discard/re-enable semantics; malformed descriptor formats or partial socket sends can otherwise desynchronize the ring.
