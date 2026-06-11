# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/rx.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/rx.c`
- Purpose: RX-side parser for CARL9170 USB traffic. It demultiplexes firmware command/event responses vs. 802.11 data, reconstructs streamed/A-MPDU RX frames, derives `ieee80211_rx_status`, and hands packets to mac80211.
- Important symbols: `carl9170_handle_command_response()`, `carl9170_rx_untie_data()`, `carl9170_rx_stream()`, `carl9170_rx_mac_status()`, `carl9170_rx_phy_status()`, `carl9170_ps_beacon()`, `carl9170_ba_check()`. `carl9170_check_sequence()` guards monotonic firmware response sequencing and restarts on gaps.
- Dependencies/config: Linux USB/mac80211 APIs, `ath_is_mybeacon()` from shared ATH code, CARL9170 firmware protocol structs/macros from local headers, optional `CONFIG_CARL9170_WPC` GPIO/WPS handling.
- Integration role: This is the driver’s RX choke point. `usb.c` feeds raw URB payloads here; `tx.c` relies on RX-side BA sniffing to synthesize BAR acks; power-save state and beacon refresh behavior are updated from RX traps/beacons.
- Risks: Many restart-on-corruption paths (`CARL9170_RR_*`), clipped stream recovery state (`rx_failover_missing`), mixed locking/RCU paths, and `BUG()` on impossible modulation/MPDU tags. RX status for middle/last A-MPDU subframes reuses cached PLCP from the first subframe, so debugging per-frame PHY discrepancies needs that in mind.
- Study notes: The `0xffff` x6 marker is the command-stream discriminator. `carl9170_rx_copy_data()` deliberately adjusts skb headroom for QoS/A4 alignment quirks before calling `ieee80211_rx()`.
