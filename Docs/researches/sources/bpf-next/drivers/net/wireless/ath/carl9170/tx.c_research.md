# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/tx.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/tx.c`
- Purpose: TX-side queueing, rate setup, device memory accounting, AMPDU scheduling, BAR tracking, beacon upload, and TX status reconciliation for CARL9170.
- Important symbols: `carl9170_tx_prepare()`, `carl9170_tx_apply_rateset()`, `carl9170_tx_physet()`, `carl9170_tx_ampdu()`, `carl9170_tx_status()`, `carl9170_tx_process_status()`, `carl9170_update_beacon()`. `carl9170_tx_info` refcounting bridges USB completion and mac80211 status delivery.
- Dependencies/config: mac80211 rate control/AMPDU APIs, CARL9170 TX descriptor layout from `wlan.h`, firmware memory geometry from `ar->fw.*`, USB upload path via `carl9170_usb_tx()`.
- Integration role: Central producer for USB TX. Frames are wrapped in CARL9170 superframes, placed on pending queues, uploaded by `usb.c`, and completed later from firmware TX status traps or error fallback. Beacon programming also writes directly into firmware memory/registers.
- Risks: Heavy coupling between queue mapping and hardware quirks; `__carl9170_get_queue()` forces all traffic to one AC when HT is enabled to avoid freezes. Device memory cookies prevent double-free but comments note a race. Beacon upload has an explicit out-of-bounds access warning when comparing trailing partial words. Many timeout paths escalate to device restart.
- Study notes: BAR success is inferred indirectly by RX-side BA matching, not hardware status. AMPDU bookkeeping uses bitmap/sequence window state per TID and only marks final frames with immediate BA aggregation summaries.
