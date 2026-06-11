# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/dmfe.c

Source group: `group-002443-e141cd0e861e`
Grouped report: `Docs/researches/groups/group-002443-e141cd0e861e_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/dmfe.c`
- Purpose: standalone PCI driver for Davicom DM910x/DM9009-class NICs within the Tulip-family tree, with custom descriptor format, SROM parsing, PHY bit-banging, HomePNA support, timer-based recovery, and basic ethtool WoL.
- Important symbols/configuration: `struct dmfe_board_info` contains descriptor pools, tx/rx ring pointers, PHY/media state, HPNA settings, WOL mode, and stats; module params (`debug`, `mode`, `cr6set`, `chkmode`, `HPNA_*`, `SF_mode`) materially alter behavior; `dmfe_init_dm910x()`, `dmfe_start_xmit()`, `dmfe_rx_packet()`, and `dmfe_timer()` are core paths.
- Dependencies/integration: uses PCI I/O-mapped registers, coherent DMA for descriptors and TX buffer pool, custom serial ROM and MII bit-banging, netdev APIs, and optional OF check on SPARC to defer some onboard devices to the main Tulip driver.
- Risks: highly stateful legacy code with manual queue accounting (`tx_packet_cnt`, `tx_queue_cnt`, `rx_avail_cnt`), periodic reset heuristics, and special-case chip/board revisions; RX path contains direct CRC recheck in “check mode”; PHY access is hand-rolled and timing-sensitive.
- Study notes: unlike `de2104x.c`, this driver embeds board policy, PHY management, and recovery in one large file; the timer is a major control loop for link sensing, timeout detection, and reset escalation.
