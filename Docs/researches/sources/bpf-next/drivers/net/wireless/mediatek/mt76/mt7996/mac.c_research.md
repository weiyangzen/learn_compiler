# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/mac.c

Source group: `group-002843-613ac156e904`
Grouped report: `Docs/researches/groups/group-002843-613ac156e904_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/mac.c`
- Purpose: MAC datapath and runtime control. It parses RX descriptors, builds TX descriptors/TXPs, handles TX completion/TXS, maintains per-station airtime and signal stats, runs reset/recovery flows, performs periodic watchdog/stat collection, drives DFS/TWT logic, and processes RRO-delivered frames.
- Important symbols/configuration:
  - RX path:
    - `mt7996_rx_check()` filters non-data packet types before full processing.
    - `mt7996_queue_rx_skb()` dispatches TX free, RX event, TXS, firmware-monitor, and normal packets.
    - `mt7996_mac_fill_rx()` is the core RX descriptor parser; it handles checksum offload flags, decryption metadata, header translation, A-MSDU/A-MPDU state, radiotap decoding, and aggregation metadata.
    - `mt7996_reverse_frag0_hdr_trans()` reconstructs 802.11 headers for mesh fragment cases where hardware only produced 802.3.
    - `mt7996_mac_fill_rx_rate()` decodes PHY mode/MCS/NSS/GI/BW into `mt76_rx_status`.
  - TX path:
    - `mt7996_mac_write_txwi_8023()`, `mt7996_mac_write_txwi_80211()`, `mt7996_mac_write_txwi()` populate hardware TX descriptors.
    - `mt7996_tx_prepare_skb()` consumes a token, fixes special MLO EAPOL addressing in software, builds TXWI/TXP, and prepares DMA buffers.
    - `mt7996_mac_tx_free()` and `mt7996_mac_add_txs[_skb]()` process completion and per-frame TX status feedback.
  - Station bookkeeping: `mt7996_mac_sta_poll()` refreshes airtime counters and ACK RSSI from WTBL; `mt7996_mac_sta_rc_work()` forwards RC changes to firmware.
  - RRO datapath: `mt7996_rro_rx_process()` reconstructs RX frames from reorder-offload address/session state and RX tokens; page-cache helpers manage its page map/cache.
  - Recovery/reset:
    - `mt7996_mac_restart()`, `mt7996_mac_full_reset()`, `mt7996_mac_reset_work()`, `mt7996_reset()`, `mt7996_mac_dump_work()`.
    - `mt7996_wait_reset_state()` synchronizes with firmware-reported SER states.
  - Periodic/telemetry: `mt7996_mac_work()`, `mt7996_mac_update_stats()`, `mt7996_mac_reset_counters()`, `mt7996_update_channel()`, `mt7996_mac_update_beacons()`.
  - DFS/TWT: `mt7996_dfs_*` helpers manage radar detector state; `mt7996_mac_add_twt_setup()` and `mt7996_mac_twt_teardown_flow()` implement negotiated TWT scheduling/bookkeeping.
- Dependencies:
  - Depends on register/descriptor layouts from `mt7996.h`/`mac.h` and `mt76_connac3_mac` conventions.
  - MCU helpers are invoked for BA/TWT/DFS/recovery/beacon/rate control; the file mixes local descriptor work with FW-driven policy.
  - mac80211 integration is deep: `ieee80211_sta_register_airtime`, TX status APIs, aggregation APIs, active-interface iteration, and station/VIF link objects are all used directly.
  - WED/NPU branches affect RX/TX completion, PPE, RRO, forward-path handling, and reset flows.
- Integration role:
  - This is the runtime “engine room” after init: packets and recovery events mostly flow through here.
  - RX and TX helper functions are the counterparts to queue callbacks and `ieee80211_ops` methods implemented in `main.c`.
  - The reset path reconnects MCU, DMA, WED/NPU, beacon state, and per-PHY watchdog scheduling after faults.
- Risks:
  - Descriptor parsing is dense and branch-heavy; malformed bounds or wrong group-presence assumptions could corrupt skb state.
  - MLO handling is subtle: WCID/link remapping, EAPOL software address translation, and aggregation state being stored on the primary link all create cross-link invariants.
  - RRO processing combines shared page caches, RX token recycling, DMA sync, and hardware signatures; bugs here are likely memory-lifetime or double-free style failures.
  - Recovery code disables NAPI/workers/queues and replays hardware init; ordering regressions could cause deadlock or partial reinit.
  - TWT scheduling uses a simple sorted list and local slotting rules; correctness depends on firmware accepting the same timing assumptions.
- Study notes:
  - Best reading order: RX parse path -> TX descriptor path -> TX free/TXS -> reset/recovery -> RRO -> DFS/TWT.
  - Track the distinction between “normal RX skb path” and “RRO-indicated reconstructed path”; they converge at `mt7996_queue_rx_skb()`.
  - When following stats, separate WTBL-derived per-station counters from MIB register snapshots and TXS-derived rate stats.
