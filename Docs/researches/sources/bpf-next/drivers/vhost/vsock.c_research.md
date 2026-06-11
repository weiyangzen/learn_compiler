# Research: sources/bpf-next/drivers/vhost/vsock.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/vhost/vsock.c`
- Implements the `vhost-vsock` character device and bridges virtio-vsock traffic between guest virtqueues and the kernel vsock transport layer.
- Key pieces: `struct vhost_vsock` wraps `vhost_dev`, TX/RX virtqueues, CID/hash membership, pending host->guest skb queue, and reply accounting; `vhost_transport` plugs into `vsock_core`; `vhost_transport_do_send_pkt()`, `vhost_vsock_handle_tx_kick()`, and `vhost_vsock_handle_rx_kick()` drive guest/host packet movement.
- Integration/risk/study notes: depends on vhost core, virtio-vsock headers, `af_vsock`, sk_buffs, RCU, and miscdevice/ioctl plumbing; correctness risks center on reply throttling via `queued_replies`, partial packet splitting for seqpacket/EOM flags, CID uniqueness/orphan reset handling, and start/stop ownership sequencing.
