# Research: sources/bpf-next/include/linux/virtio_vsock.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/virtio_vsock.h`
Defines the internal virtio-vsock transport contract above the UAPI header: SKB layout helpers, per-socket state (`struct virtio_vsock_sock`), packet metadata (`struct virtio_vsock_pkt_info`), and the transport vtable (`struct virtio_transport`). Key symbols are `VIRTIO_VSOCK_SKB_HEADROOM`, `virtio_vsock_hdr()`, the alloc/queue helpers, RX/TX virtqueue indices, and the large set of `virtio_transport_*` prototypes that higher layers call for stream/dgram/seqpacket operations and credit-based flow control. Depends on `socket.h`, `sock.h`, `af_vsock.h`, and `uapi/linux/virtio_vsock.h`; risks/study points are SKB head/data_len invariants, locking split between `tx_lock` and `rx_lock`, and the fact that `virtio_vsock_hdr()` assumes the header lives at `skb->head`.
