# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/tx.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/tx.c`
- Purpose: common TX descriptor filling, per-packet metadata derivation, TX report tracking, reserved-page/H2C SKB construction, and mac80211 TXQ draining.
- Important symbols: `rtw_tx_fill_tx_desc()`, `rtw_tx_pkt_info_update()`, `rtw_tx()`, `rtw_tx_report_enqueue/handle`, reserved-page builders, queue helpers `rtw_txq_*`, and mapping helpers `rtw_tx_ac_to_hwq()` / `rtw_tx_queue_mapping()`.
- Dependencies: mac80211 TX info/queue APIs, chip descriptor sizes and ops, DM fixed-rate state, station capabilities (HT/VHT/MCS), HCI `tx_write`/`tx_kick_off`, and firmware TX-report C2H parsing.
- Integration role: converts mac80211 frames into hardware descriptors and HCI submissions, while maintaining per-packet sequencing/reporting and basic statistics.
- Risks: rate selection is optimistic/highest-capability unless fixed by DM or management rules; TX report purge is timer-based and drops queued report waiters wholesale on timeout.
- Study notes: separate mental models are needed for immediate `rtw_tx()` submission and deferred mac80211 TXQ flow via `__rtw_tx_work()`.
