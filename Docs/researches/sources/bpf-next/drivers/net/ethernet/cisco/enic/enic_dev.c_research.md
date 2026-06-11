# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_dev.c

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_dev.c`
- Purpose: wrappers around firmware/vNIC devcmd operations with ENIC-specific locking, minor policy, and status translation.
- Important symbols: helpers for firmware info/stats dump, MAC/VLAN/filter programming, notify/hang hooks, ingress VLAN rewrite setup, enable/disable reference counting, and `enic_dev_status_to_errno()` mapping firmware status codes to Linux errno values.
- Dependencies: every helper serializes on `devcmd_lock` and delegates to hidden `vnic_dev_*` / `enic_add_vlan` / `enic_del_vlan` calls.
- Integration role: isolates `enic_main.c`, ethtool, and port-profile code from raw devcmd locking patterns.
- Risks/study notes: `enic_dev_enable()`/`enic_dev_disable()` maintain a software `enable_count`; imbalance across callers would desynchronize hardware state from expectations.
