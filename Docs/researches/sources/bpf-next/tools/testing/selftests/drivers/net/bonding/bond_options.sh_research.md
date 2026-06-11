# Research: sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_options.sh

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/bonding/bond_options.sh`
Large option-coverage suite for mode 1/5/6 behavior: `prio`, `arp_validate`, `num_grat_arp`, `fail_over_mac`, and VLAN-over-bond checks. Important helpers include skip probes (`skip_prio`, `skip_ns`), state trackers (`active_slave_changed`, `check_active_slave`), traffic/counter tests (`garp_test`, `vlan_over_bond_*`), and MAC-policy checks (`check_all_mac_same`, `check_backup_slave_mac_inherit`, etc.). Risk/study note: there is a likely typo in `arp_validate_mcast()` using `${m_maddr}` instead of `${g_maddr}`, and the suite depends heavily on `jq`, tc counters, and timing.
