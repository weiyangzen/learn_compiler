# Research: sources/bpf-next/drivers/net/wireguard/netlink.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/netlink.c`
Purpose: handwritten generic-netlink control plane for querying and mutating devices/peers/allowed IPs. Important symbols: `lookup_interface`, `get_peer`, `set_allowedip`, `set_peer`, `wg_get_device_*`, `wg_set_device_doit`, `genl_family`.
Dependencies/integration: uses generated policies, peer/allowedip/hash tables, socket endpoint updates, and static identity management to implement userspace configuration. Risks/study notes: device update generation and dump cursors handle partial dumps under mutation; careful secret zeroing (`memzero_explicit`) exists for private/preshared keys; permissions for fwmark/listen port are checked against `creating_net->user_ns`.
