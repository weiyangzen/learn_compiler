# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-selftest.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-selftest.c`
- Purpose: implements ethtool offline self-tests using loopback packet injection and validation.
- Important symbols: `struct xgbe_test`, `xgbe_selftests[]`, `__xgbe_test_loopback`, `xgbe_test_mac_loopback`, `xgbe_test_phy_loopback`, `xgbe_test_sph`, `xgbe_test_jumbo`, and string/count helpers.
- Dependencies/config: uses `net/selftests.h` packet helpers (`net_test_get_skb`, `struct net_test_priv`, `NET_TEST_PKT_MAGIC`), driver loopback controls (`xgbe_enable_mac_loopback`, `phy_loopback`), and ext stats (`rx_split_header_packets`).
- Integration role: hooked into ethtool via `.self_test`, `.get_strings`, and `.get_sset_count`; gives userspace a way to verify MAC loopback, PHY loopback, split-header handling, and jumbo receive path.
- Risks: only supports offline tests and requires carrier up; failures in loopback enabling abort the sequence early. PHY loopback depends on `dev->phydev`, so support varies by configuration.
- Study notes: validation inspects full Ethernet/IP/TCP/UDP framing plus a selftest payload header; split-header verification is indirect, using packet success plus a counter increment check.
