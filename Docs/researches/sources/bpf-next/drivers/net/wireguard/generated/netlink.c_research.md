# Research: sources/bpf-next/drivers/net/wireguard/generated/netlink.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/generated/netlink.c`
Purpose: auto-generated generic-netlink policy/ops table from `wireguard.yaml`. Important symbols: `wireguard_wgallowedip_nl_policy`, `wireguard_wgpeer_nl_policy`, per-command device policies, `wireguard_nl_ops`.
Dependencies/integration: consumed by handwritten `netlink.c` via `genl_family.split_ops`; this is the ABI contract for userspace `WG_CMD_GET_DEVICE`/`SET_DEVICE`. Risks/study notes: generated file should not be hand-edited; policy lengths and flag masks are the primary ABI-relevant details.
