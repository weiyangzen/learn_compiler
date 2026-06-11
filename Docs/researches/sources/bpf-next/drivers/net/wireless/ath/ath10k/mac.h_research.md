# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.h

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.h`
- Purpose: central MAC-layer interface header for ath10k; exposes creation/registration, scan/offchannel management, beacon handling, TX queue helpers, and misc per-vif/per-peer helpers used by the rest of the driver.
- Important symbols: `WEP_KEYID_SHIFT` encodes key-id placement; `struct ath10k_generic_iter` is a small iterator context carrier; `struct rfc1042_hdr` is the packed LLC/SNAP header layout for 802.11 payload encapsulation.
- Key API surface: lifecycle (`ath10k_mac_create/register/unregister/destroy`), scan completion/work (`ath10k_scan_finish`, timeout worker), offchannel/mgmt TX purge+work, TX locking, TXQ lookup/push, rfkill, bitrate/rate-index conversion, per-vdev TX pause handling.
- Inline behavior: `ath10k_tx_h_seq_no()` assigns 802.11 sequence numbers from `arvif->tx_seq_no` when mac80211 requests driver-side sequencing. It increments by `0x10` on first fragment and preserves only fragment bits in `seq_ctrl`.
- Dependencies: Linux `mac80211` types and callbacks, plus ath10k core types from `core.h`; several declarations depend on WMI enums and workqueue infrastructure defined elsewhere.
- Integration role: this header is the contract between ath10k MAC implementation and the rest of the driver, especially `mac80211` glue and workqueue-driven control paths.
- Risks/study notes: many functions imply locking/state preconditions but the header cannot enforce them; the inline sequence logic depends on valid `vif->drv_priv`, writable `skb->data`, and correct fragment flag usage by callers.
