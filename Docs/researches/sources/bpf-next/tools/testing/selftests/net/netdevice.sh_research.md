# Research: sources/bpf-next/tools/testing/selftests/net/netdevice.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netdevice.sh`
Purpose: generic interface smoke test that brings interfaces up/down, tries MAC reconfiguration, and toggles ethtool offload features. Important functions are `kci_net_start`, `kci_net_setup`, `kci_netdev_ethtool`, and `kci_test_netdev`; it enumerates `eth*`/`enp*s*` devices or creates a fallback `veth` pair. Dependencies: root, `ip`, optionally `ethtool`. Risks/study notes: mostly operational rather than strict correctness testing; extensive `grep`/return-code parsing, limited device discovery patterns, and IP assignment is intentionally skipped/XFAIL rather than validated.
