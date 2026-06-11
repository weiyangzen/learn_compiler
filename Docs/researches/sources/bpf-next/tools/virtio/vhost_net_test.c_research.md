# Research: sources/bpf-next/tools/virtio/vhost_net_test.c

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/vhost_net_test.c`
End-to-end userspace test for `/dev/vhost-net` with TAP and AF_PACKET traffic. Important symbols are `struct vq_info`, `struct vdev_info`, `tun_alloc()`, `vhost_vq_setup()`, `vq_reset()`, `run_rx_test()`, and `run_tx_test()`, which exercise vring setup, backend attachment, and packet round-trips. Risks are strong environmental dependencies (devices, privileges, host networking) and assert-based error handling.
