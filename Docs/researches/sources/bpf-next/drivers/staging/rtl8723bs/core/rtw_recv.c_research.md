# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_recv.c

Source group: `group-003344-b6705b39ff7c`
Grouped report: `Docs/researches/groups/group-003344-b6705b39ff7c_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_recv.c`
Receive-path core for frame-object lifecycle, 802.11 validation/classification, decryption/MIC checking, fragmentation reassembly, AMSDU/A-MPDU handling, AP power-save interactions, and final skb indication to the network stack.

Key symbols and configuration:
- `_rtw_init_recv_priv()` allocates and aligns the `recv_frame` pool, initializes queues, starts HAL RX support, and arms periodic signal-stat sampling.
- Queue primitives (`rtw_alloc_recvframe`, `rtw_free_recvframe`, `rtw_enqueue_recvframe`, `rtw_dequeue_recvbuf`, `rtw_free_uc_swdec_pending_queue`) underpin the whole RX pipeline.
- Security path is split across `decryptor()`, `recvframe_chkmic()`, `portctrl()`, and `validate_80211w_mgmt()`.
- Frame classification is done in `validate_recv_frame()`, with subtype-specific helpers:
  - `validate_recv_mgnt_frame()`
  - `validate_recv_ctrl_frame()`
  - `validate_recv_data_frame()`
  - per-direction data checks `sta2sta_data_frame()`, `ap2sta_data_frame()`, `sta2ap_data_frame()`
- Fragment and reorder support:
  - `recvframe_chk_defrag()` / `recvframe_defrag()`
  - `recv_reorder_ctrl` helpers `check_indicate_seq()`, `enqueue_reorder_recvframe()`, `recv_indicatepkts_in_order()`, `recv_indicatepkt_reorder()`
- Payload conversion and indication:
  - `wlanhdr_to_ethhdr()` decapsulates 802.11 + LLC/SNAP into Ethernet.
  - `amsdu_to_msdu()` and `rtw_alloc_msdu_pkt()` split A-MSDU aggregates.
  - `rtw_recv_indicate_pkt()` and `rtw_recv_indicatepkt()` hand packets to either AP forwarding or the kernel stack.
- `rtw_signal_stat_timer_hdl()` computes smoothed signal strength/quality from sampled RX metadata.

Dependencies and integration role:
- Tightly integrated with `sta_info`/`sta_priv`, `security_priv`, `mlme_priv`, MLME dispatch (`mgt_dispatcher()` from `rtw_mlme_ext.c`), HAL RX metadata, skb allocation, cfg80211 MIC reporting, and transmit-side buffered-delivery helpers for AP power save.
- Acts as the first substantial software stage after hardware RX descriptor parsing: it authenticates packet context, updates per-station statistics, handles crypto/802.11e/11n/11w policy, and converts frames into Linux network packets.

Risks and sharp edges:
- RX processing is stateful and queue-heavy; mistakes in list ownership or `precv_frame->u.hdr.pkt` lifetime are easy to introduce.
- `recv_func_posthandle()` appears to increment `rx_drop` unconditionally via the `_recv_data_drop` label, even after successful processing.
- Defrag/reorder code assumes careful sequence handling; duplicates and window movement are manual and sensitive to wraparound behavior.
- TKIP/WPA paths have deferred software-decrypt handling via `uc_swdec_pending_queue`, which can interact poorly with frame-pool pressure.
- 802.11w validation includes frame rewriting after decryption for protected management frames; that is subtle and easy to break.
- AP power-save logic in `validate_recv_ctrl_frame()`, `process_pwrbit_data()`, and `process_wmmps_data()` couples RX control/data frames directly to TX queue release and TIM updates.

Study notes:
- Read the file as a pipeline: pool/queue setup -> frame validation -> decrypt/defrag/port control -> reorder/decapsulation -> indication.
- The main RX path is `rtw_recv_entry()` -> `recv_func()` -> `recv_func_prehandle()` -> `recv_func_posthandle()`.
- For data frames, the most important boundary is between 802.11 validation (`validate_recv_data_frame`) and payload conversion (`wlanhdr_to_ethhdr` / `amsdu_to_msdu`).
- For integration with MLME research, note that management frames are counted here but handed off to `mgt_dispatcher()` for actual state-machine handling.
