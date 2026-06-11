# Research: sources/bpftrace/src/stdlib/include/linux/netdev.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/netdev.h`
- Purpose: auto-generated YNL UAPI for the generic `netdev` netlink family, focused on XDP capabilities, page pools, NAPI, queues, qstats, DMA-buf bindings, and commands.
- Important symbols: family identity (`NETDEV_FAMILY_NAME`, `NETDEV_FAMILY_VERSION`), feature enums (`netdev_xdp_act`, `netdev_xdp_rx_metadata`, `netdev_xsk_flags`), queue/scope enums, attribute enums (`NETDEV_A_*` for device/page-pool/NAPI/queue/qstats/dmabuf), command enum (`NETDEV_CMD_*`), and multicast group names.
- Dependencies: none included directly in this fragment; it is pure constant definitions.
- Integration role: machine-generated schema header for generic-netlink netdev management/telemetry paths rather than rtnetlink.
- Risks/study notes: since it is generated from YAML, ABI changes should track the spec, not hand edits; sparse numbering with gaps (for stats attrs) suggests stable wire numbering rather than contiguous source order.
