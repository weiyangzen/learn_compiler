# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/p2p.c

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/p2p.c`
- Purpose: implements P2P Notice of Absence IE generation and per-vdev storage/update for ath10k AP/P2P operation.
- Important symbols: `ath10k_p2p_noa_ie_fill()` builds a vendor-specific P2P IE from `struct wmi_p2p_noa_info`; `ath10k_p2p_noa_ie_len_compute()` decides whether an IE should exist and how large it is.
- State handling: `ath10k_p2p_noa_ie_assign()` replaces `arvif->u.ap.noa_data/noa_len` under `ar->data_lock`; `__ath10k_p2p_noa_update()` clears old state, allocates a fresh IE with `GFP_ATOMIC`, fills it, and reassigns it.
- Integration role: `ath10k_p2p_noa_update()` is the lock-taking public entrypoint; `ath10k_p2p_noa_update_by_vdev_id()` bridges firmware/WMI events to the active mac80211 interface list via `ieee80211_iterate_active_interfaces_atomic()`.
- Dependencies: `core.h`, `wmi.h`, `mac.h`, `p2p.h`, mac80211 P2P attribute structs/constants, kernel allocation and locking primitives.
- Risks: IE fill length and descriptor count must stay consistent with length computation; allocation failure silently leaves NOA absent; descriptor fields mix explicit endian conversion and direct assignment, so protocol struct definitions must remain aligned with firmware expectations.
- Study notes: the code stores the generated IE blob, not parsed state. The real consumer is elsewhere, likely beacon/probe-response composition.
