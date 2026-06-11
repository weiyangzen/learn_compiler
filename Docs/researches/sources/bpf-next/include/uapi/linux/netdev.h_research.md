# Research: sources/bpf-next/include/uapi/linux/netdev.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netdev.h`
- Purpose: Auto-generated generic-netlink schema for modern netdev management and introspection: XDP features, page pools, NAPI, queues, qstats, DMABUF, leases, and queue creation/binding.
- Important symbols/deps: Family name/version plus many enum-only schemas: XDP feature bitmasks, XSK flags, queue types, NAPI threading state, and attr sets like `NETDEV_A_DEV_*`, `NETDEV_A_PAGE_POOL_*`, `NETDEV_A_QUEUE_*`, `NETDEV_A_QSTATS_*`, with commands `NETDEV_CMD_*`.
- Integration/risk/study notes: This header is large but purely declarative; understanding nesting and attribute namespaces is more important than memorizing values; generated origin implies consumers should track YAML spec changes for ABI evolution.
