# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_selftests.c

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_selftests.c`
- Purpose: offline ethtool selftest suite covering loopback, filters, offloads, schedulers, parser rules, and timestamped transmission behavior.
- Important symbols: packet builders `stmmac_test_get_udp_skb()` / `stmmac_test_get_arp_skb()`, core executor `__stmmac_test_loopback()`, many feature-specific test functions, and the `stmmac_selftests[]` manifest consumed by `stmmac_selftest_run()`.
- Test mechanics: injects crafted SKBs via `dev_direct_xmit()`, installs temporary `packet_type` handlers, validates magic/header fields, and toggles MAC or PHY loopback as required per test case.
- Dependencies: deep use of net/core facilities, VLAN APIs, PHY loopback, tc offload entry points (`stmmac_tc_setup_cls[_u32]`, `stmmac_tc_setup_etf`), RSS, ARP offload, MMC counters, XDP-unrelated RX/TX queue plumbing, and many driver capability flags.
- Integration role: exposes ethtool offline diagnostics and indirectly verifies hardware blocks like hash/perfect filters, RX parser, SA insertion/replacement, VLAN filters/insertion, L3/L4 classification, ARP offload, jumbo DMA paths, SPH, and TBS/ETF.
- Risks: tests mutate live device state aggressively: promiscuity, loopback modes, VLAN table entries, PHY settings, RSS disable/enable, RX queue stop/start, and scheduler state. Cleanup paths are present but complex; partial failures could leave transient state behind until reopen/reset.
- Study notes: packet IDs are global via `stmmac_test_next_id`; several “negative” tests rely on timeouts meaning success. HASH VLAN tests explicitly choose adjacent IDs to minimize false positives, acknowledging hardware hash collisions.
