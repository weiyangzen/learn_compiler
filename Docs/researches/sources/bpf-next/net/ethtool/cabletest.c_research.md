# Research: sources/bpf-next/net/ethtool/cabletest.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/cabletest.c`
Purpose: generic-netlink ethtool actions and notification builders for PHY cable tests and TDR cable diagnostics. Important symbols: action policies `ethnl_cable_test_act_policy` / `ethnl_cable_test_tdr_act_policy`, request entrypoints `ethnl_act_cable_test()` and `ethnl_act_cable_test_tdr()`, notification helpers such as `ethnl_cable_test_alloc()`, `ethnl_cable_test_result_with_src()`, `ethnl_cable_test_fault_length_with_src()`, `ethnl_cable_test_amplitude()`, and `ethnl_cable_test_step()`. Dependencies/integration: routed through global `ethtool_phy_ops`, requires PHY attachment lookup under RTNL and `netdev_lock_ops()`, and uses multicast generic-netlink notifications backed by temporary state stored on `struct phy_device` (`skb`, `ehdr`, `nest`). Risks/study notes: only drivers exposing the relevant PHY ops are supported; buffer sizing assumes worst-case TDR samples for 150m cables; TDR config validation rejects invalid pair IDs and distances, and effectively disallows `first == last` because any nonzero step then exceeds the range.
