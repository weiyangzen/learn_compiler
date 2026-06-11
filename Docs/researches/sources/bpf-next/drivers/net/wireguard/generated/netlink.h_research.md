# Research: sources/bpf-next/drivers/net/wireguard/generated/netlink.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/generated/netlink.h`
Purpose: declarations for generated netlink policies, ops table, and handwritten command handlers. Important symbols: `wireguard_nl_ops[2]`, `wg_get_device_*`, `wg_set_device_doit`.
Dependencies/integration: bridges generated YNL metadata and handwritten implementation. Risks/study notes: function signatures and array sizes are part of the kernel/userspace control-plane boundary.
