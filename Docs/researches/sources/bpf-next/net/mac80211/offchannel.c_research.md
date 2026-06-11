# Research: sources/bpf-next/net/mac80211/offchannel.c

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/offchannel.c`
- Purpose: manages remain-on-channel (ROC), off-channel management TX, and software fallback when the driver lacks native ROC support.
- Important symbols:
  - `ieee80211_offchannel_stop_vifs()` and `ieee80211_offchannel_return()` bracket software off-channel transitions: stop queues, beaconing, and STA PS state before leaving; restore them on return.
  - `ieee80211_start_roc_work()` is the main ROC enqueue/coalescing function. It creates `ieee80211_roc_work`, supports both normal ROC and mgmt TX, tries immediate launch when possible, and coalesces compatible requests.
  - `_ieee80211_start_next_roc()` starts the next pending ROC using either `drv_remain_on_channel()` or software channel switching.
  - `ieee80211_cancel_roc()` cancels queued or active ROC, with special handling for hardware-assisted races.
  - `ieee80211_mgmt_tx()` decides whether a management frame can go on-channel or needs ROC, handles link/channel selection, CSA counter patching, ACK tracking, and off-channel enqueue.
- Dependencies/configuration:
  - Relies on wiphy work items `hw_roc_start`, `hw_roc_done`, and delayed work `roc_work`.
  - Integrates with cfg80211 callbacks: `cfg80211_ready_on_channel`, `cfg80211_remain_on_channel_expired`, `cfg80211_tx_mgmt_expired`, `cfg80211_mgmt_tx_status`.
  - Uses `local->ops->remain_on_channel` to choose HW vs SW path; SW path requires `local->emulate_chanctx`.
- Integration role: central broker for cfg80211 ROC/mgmt-TX requests, driver ROC callbacks, and the rest of mac80211 interface/channel state.
- Risks:
  - ROC coalescing is stateful and timing-sensitive; started/not-started/hw_begun distinctions are critical.
  - Cancellation path explicitly documents race hazards with driver notifications; future changes around `hw_roc_done` ordering are high risk.
  - `ieee80211_mgmt_tx()` has many interface-type branches, including MLO and NAN exceptions; regression potential is high around off-channel eligibility.
- Study notes:
  - Model the file as two layered systems: ROC queue management, then mgmt-TX as a consumer of ROC.
  - The software ROC path temporarily repoints `local->tmp_channel` and uses the same work queue for timing.
