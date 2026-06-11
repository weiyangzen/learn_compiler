# Research: sources/bpf-next/net/9p/Kconfig

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/9p/Kconfig`
- Purpose: build configuration for the 9P core and transport modules.
- Important symbols/config: `NET_9P`, transports `NET_9P_FD`, `NET_9P_VIRTIO`, `NET_9P_XEN`, `NET_9P_USBG`, `NET_9P_RDMA`, and `NET_9P_DEBUG`.
- Dependencies: several options imply/select transport prerequisites like `INET`, `UNIX`, `VIRTIO`, `XEN`, `INFINIBAND`.
- Integration role: separates protocol core from transport backends and optional debug logging.
- Risks: build-time only; RDMA is explicitly marked experimental.
- Study notes: base `NET_9P` selects `NETFS_SUPPORT`, indicating integration with the kernel netfs layer.
