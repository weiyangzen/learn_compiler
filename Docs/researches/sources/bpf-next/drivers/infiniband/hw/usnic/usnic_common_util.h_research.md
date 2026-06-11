# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_common_util.h

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_common_util.h`
Purpose: shared utility for synthesizing an RDMA GID from MAC + IPv4 address. Important symbols: `usnic_mac_ip_to_gid`, which builds a link-local-style prefix, embeds IPv4 in bytes 4..7, and derives EUI-48 in bytes 8..15. Dependencies/integration: used by query-device/query-gid paths and node GUID derivation. Risks/study notes: GID format is usNIC-specific and depends on current MAC/IP state; zero IP still yields a deterministic but potentially non-routable GID.
