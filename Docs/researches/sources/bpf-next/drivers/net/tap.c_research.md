# Research: sources/bpf-next/drivers/net/tap.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/tap.c`
Purpose: common TAP backend library that exposes character devices/files representing per-queue packet endpoints and connects them to a `tap_dev` owned by another netdevice-style driver.

- Important symbols: queue lifecycle (`tap_set_queue`, `tap_enable_queue`, `tap_disable_queue`, `tap_put_queue`), ingress bridge `tap_handle_frame()`, userspace I/O paths (`tap_get_user`, `tap_put_user`, `tap_do_read`, `tap_sendmsg`, `tap_recvmsg`), cdev management (`tap_create_cdev`, `tap_destroy_cdev`), and minor allocation via `major_info`/`idr`.
- Dependencies: skbuff/ptr_ring/socket core, rtnl+RCU synchronization, virtio net header helpers from `tun_vnet.h`, zerocopy and XDP buffer support, and embedding driver callbacks stored in `struct tap_dev`.
- Integration role: outbound packets from a lower device are intercepted by `tap_handle_frame()` and queued to a selected `tap_queue`; inbound userspace writes are converted into skbs and transmitted through `dev_queue_xmit()`.
- Configuration/behavior: supports `IFF_VNET_HDR`, multiqueue, tun/tap-compatible ioctls, optional zerocopy when lower device features permit, and receive-side segmentation/GSO mediation.
- Risks: subtle RCU/reference counting between `tap_dev`, `tap_queue`, file lifetime, and pending skb ownership; queue index reshuffling in `tap_disable_queue()` must stay consistent under concurrent readers; ioctl offload logic inverts some tun/tap expectations for RX offloads.
- Study notes: read the top RCU comment carefully; the code is a library, not a standalone device driver, so `tap_dev` methods like `count_rx_dropped`/`update_features` are supplied elsewhere.
