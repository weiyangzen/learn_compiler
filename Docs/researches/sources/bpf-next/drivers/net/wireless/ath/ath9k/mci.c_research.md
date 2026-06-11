# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/mci.c

Source group: `group-002763-f1b1fb13675c`
Grouped report: `Docs/researches/groups/group-002763-f1b1fb13675c_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/mci.c`
Purpose: Bluetooth MCI coexistence runtime logic for AR9003-class hardware. It maintains BT profile state, derives coexistence timing/stomp policy, processes MCI messages/interrupts, allocates MCI DMA buffers, and adjusts WLAN behavior based on BT activity and RSSI.

Important symbols/configuration:
- Profile bookkeeping: `ath_mci_find_profile()`, `ath_mci_add_profile()`, `ath_mci_del_profile()`, `ath_mci_flush_profile()`.
- Coexistence policy: `ath_mci_update_scheme()`, `ath_mci_adjust_aggr_limit()`, `ath_mci_set_concur_txprio()`.
- Message processing: `ath_mci_cal_msg()`, `ath_mci_msg()`, `ath_mci_process_profile()`, `ath_mci_process_status()`, `ath_mci_intr()`.
- Setup/control: `ath_mci_setup()`, `ath_mci_cleanup()`, `ath_mci_enable()`, `ath9k_mci_update_wlan_channels()`, `ath9k_mci_set_txpower()`, `ath9k_mci_update_rssi()`.

Dependencies:
- DMA coherent allocation for scheduler/GPM buffers.
- AR9003 MCI hardware helpers from `ar9003_mci.h` and `ath9k.h`: message senders, state flags, interrupt retrieval, version/channel notification, BT coexistence programming.
- Workqueue via `sc->mci_work`.

Integration role:
- Supplies the BT-side coexistence policy updates consumed by generic BTCOEX code and hardware registers.
- Hooks into reset flow (`RESET_TYPE_MCI`), interrupt flow, RSSI tracking, and 2.4GHz channel changes.

Risks:
- `memcpy(entry, info, 10)` and similar fixed-size copies assume the wire/profile struct prefix stays exactly 10 bytes; that is fragile.
- Coexistence tuning is policy-heavy and hardware-specific; wrong `duty_cycle`, `aggr_limit`, or stomp priorities can degrade either WLAN or BT severely.
- Interrupt handling recycles GPM entries in-place and bails out if reset is pending; partial processing can lose BT state transitions.

Study notes:
- Pair with `mci.h` for counters/limits and with `main.c`/`init.c` to see when MCI gets enabled and how interrupts are surfaced.
- `NUM_PROF(mci)` and the SCO/A2DP/HID/PAN counters drive most policy branches.
- Distinguish “management activity” (`num_mgmt`) from active BT profiles; both affect stomp policy.
