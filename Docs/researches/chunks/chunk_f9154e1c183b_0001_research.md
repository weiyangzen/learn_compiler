# Chunk Research: chunk_f9154e1c183b_0001

Source: `sources/linux/net/mac80211/mlme.c`
Line range: 1-8937

## Scope

This chunk covers the first 8937 lines of `net/mac80211/mlme.c`, the station/client-side MLME implementation for mac80211. It includes association/authentication setup and retries, channel and capability negotiation, association request construction, CSA handling, power-save and WMM handling, association response processing, beacon/probe/deauth/disassoc receive paths, advertised and negotiated TID-to-link mapping, connection monitoring timers, and the beginning of the PM quiesce function. The chunk ends in the middle of `ieee80211_mgd_quiesce()` under `CONFIG_PM`, so suspend/resume cleanup behavior is only partially visible here.

## Public and Exported APIs in This Chunk

- `ieee80211_sta_reset_beacon_monitor()` and `ieee80211_sta_reset_conn_monitor()` reset station beacon-loss and connection-idle timers unless hardware or driver beacon/connection monitoring owns the job.
- `ieee80211_determine_chan_mode()` is `VISIBLE_IF_MAC80211_KUNIT` and exported for KUnit. It parses AP elements, determines the AP mode and usable channel request, applies regulatory/capability downgrades, validates mandatory rate/membership selectors, and returns parsed elements or an error pointer.
- `ieee80211_calc_chandef_subchan_offset()` and `ieee80211_rearrange_tpe_psd()` are KUnit-visible helpers for subchannel/TPE reshaping.
- `ieee80211_send_pspoll()`, `ieee80211_send_nullfunc()`, and `ieee80211_send_4addr_nullfunc()` build and transmit station control/data-null frames for power-save, connection probing, and 4-address mode notification.
- `ieee80211_chswitch_done()` is exported for drivers to report CSA completion/failure.
- `ieee80211_recalc_ps()`, `ieee80211_recalc_ps_vif()`, dynamic PS work/timer callbacks, `ieee80211_dfs_cac_timer_work()`, `ieee80211_sta_handle_tspec_ac_params()`, and `ieee80211_mgd_set_link_qos_params()` update local/vif power-save and QoS state.
- `ieee80211_beacon_loss()`, `ieee80211_connection_loss()`, and `ieee80211_disconnect()` are exported driver-facing station disconnect/loss notification APIs that queue managed work.
- `ieee80211_get_reason_code_string()` maps selected WLAN reason codes to strings.
- `ieee80211_req_neg_ttlm()`, `ieee80211_process_neg_ttlm_req()`, `ieee80211_process_neg_ttlm_res()`, `ieee80211_process_ttlm_teardown()`, and exported `ieee80211_send_teardown_neg_ttlm()` handle negotiated TID-to-link mapping for MLO.
- `ieee80211_sta_rx_queued_ext()` and `ieee80211_sta_rx_queued_mgmt()` dispatch queued management frames.
- `ieee80211_sta_connection_lost()`, `ieee80211_mgd_conn_tx_status()`, and `ieee80211_sta_work()` are central station state-machine helpers for loss handling, TX-status feedback, auth/assoc retries, and active AP probing.

## Major Control Flow

### Timer and retry foundation

The file starts with auth/assoc timeout constants, retry limits, TTLM timing constants, and module parameters for nullfunc/probe retries, beacon-loss count, and probe wait time. `run_again()` is the shared timeout scheduler for `sdata->u.mgd.timer`: it only moves the timer earlier, so callers must reschedule their next pending timeout after each timer firing. This drives authentication retry, association retry, SAE continuation waits, assoc comeback waits, and AP probe timeouts.

Beacon and connection monitor timers are separate from the main managed timer. Beacon monitor expiry queues beacon/connection-loss work. Connection monitor expiry checks per-link last ACK/RX time and either reschedules to the latest active link timeout or queues monitor work to probe the AP.

### Channel, mode, and capability negotiation

`ieee80211_determine_ap_chan()` derives the AP connection mode and `cfg80211_chan_def` from parsed elements. It handles special S1G and 6 GHz cases first, then progresses legacy -> HT -> VHT -> HE -> EHT -> UHR. It validates HT primary channel, VHT/HE/EHT/UHR chandef compatibility, 6 GHz HE/EHT requirements, EHT puncturing, and UHR NPCA disabled subchannel bitmap constraints.

`ieee80211_determine_chan_mode()` loops until the parser and negotiated connection mode agree. It then validates AP-required rates/membership selectors against userspace selectors plus locally supported HT/VHT/HE/EHT/UHR selectors, applies regulatory/channel usability downgrades, and checks mandatory HT/VHT/HE/EHT MCS/NSS support. The mode only decreases, so the retry loop is intended to terminate.

`ieee80211_config_bw()` is used after association and on beacon/ML reconfig updates. It re-runs AP channel derivation, rejects AP mode changes, updates HT operation mode, downgrades AP bandwidth to the connection's negotiated bandwidth limit, rearranges 6 GHz TPE data for the used channel, and applies a changed channel request through `ieee80211_link_change_chanreq()` when requested.

### Association request construction

The request path is centered on `ieee80211_send_assoc()`. It computes an SKB size covering common management frame headers, SSID, extra IEs, FILS encryption overhead, WMM, and per-link MLO STA profile content. It builds association or reassociation headers, writes SSID and capability bits, then delegates per-link IE construction to `ieee80211_add_link_elems()`.

`ieee80211_add_link_elems()` emits supported rates, power capability, supported channels, HT/VHT/HE/EHT/UHR/S1G capability elements, 6 GHz regulatory connectivity, vendor iftype elements, and custom user IEs split into the required ordering windows. For MLO, the association link adds a Basic Multi-Link element through `ieee80211_assoc_add_ml_elem()`, which creates per-STA profile subelements for non-association links and uses `ieee80211_add_non_inheritance_elem()` to encode elements present in the outer profile but omitted from inner profiles.

The request can be FILS-encrypted via `fils_encrypt_assoc_req()`. The final request IEs are stored in `ifmgd->assoc_req_ies` for cfg80211 reporting. TX flags request status when hardware supports TX ACK status, and unencrypted association transmission is forced unless an EPP PTK exists.

### Authentication and association state machine

`ieee80211_auth()` sends auth frames, increments tries, handles SAE/EPPKE/IEEE8021X transaction/status details, arms the auth timeout, and unlinks the BSS on final timeout. `ieee80211_rx_mgmt_auth()` validates frame source, algorithm, transaction, and status. Shared-key auth may send a challenge response. SAE anti-clog/H2E/PK cases notify userspace and wait for continuation. Successful auth moves the AP STA to `IEEE80211_STA_AUTH` through `ieee80211_mark_sta_auth()` and waits for association.

`ieee80211_do_assoc()` sends an association request, increments tries, handles max retry timeout and BSS unlinking, and arms the assoc timeout. Association response handling in `ieee80211_rx_mgmt_assoc_resp()` validates BSSID/source, decrypts FILS responses if needed, parses elements, supports temporary comeback status, validates AID, checks MLO Basic Multi-Link data, and calls `ieee80211_assoc_success()` for successful responses.

`ieee80211_assoc_success()` allocates/activates link STA entries for MLO, validates initial advertised TTLM, sets valid/dormant links, prepares channels for non-association links, initializes rates/basic rates, configures link capabilities with `ieee80211_assoc_config_link()`, initializes rate control, moves AP STA to associated/authorized states, applies 4addr if needed, marks the vif associated, and starts beacon/connection monitoring.

`ieee80211_sta_work()` is the convergence point for the main MLME timer and TX status. It shortens auth/assoc waits when TX status says frames were ACKed, retries auth/assoc on timeout, destroys auth/assoc data on final failure or abandoned waits, and handles active connection polling by sending further nullfunc/probe attempts or disconnecting after retry exhaustion.

### Association state setup and teardown

`ieee80211_set_associated()` marks `ifmgd->associated`, populates each successful link with BSS state via `ieee80211_link_set_associated()`, notifies drivers of per-link or vif BSS changes, recalculates PS/SMPS, and turns carrier on.

`ieee80211_set_disassoc()` is the large cleanup path. It optionally sends deauth/disassoc, exits PS, flushes queues, clears AP/BSSID/SSID state, removes or downgrades AP/TDLS station entries, resets ERP/QoS/MU-MIMO/TX power/TPE/TTLM/EPCS/MLO state, cancels timers and delayed work, releases channel contexts, cancels ML reconfiguration, clears links, and notifies driver/cfg80211. `__ieee80211_disconnect()` wraps this for connection-loss and driver-disconnect cases, unlinking BSS entries if the AP appears unreachable.

### CSA and channel switch handling

CSA starts in `ieee80211_sta_process_chanswitch()`, called from beacons, protected/unprotected action frames, and cross-link MLO profiles. It parses CSA/ECSA elements, handles already-active CSA state, treats unprotected public action frames as advisory/quiet-only, rejects band changes or unusable chandefs, tears down TDLS peers, checks driver/channel-context support, calls driver pre-switch, reserves channel contexts, blocks queues if required, notifies cfg80211, and schedules driver or software switch completion.

`ieee80211_csa_switch_work()` finalizes reserved channel contexts or validates software/driver switch completion. `ieee80211_chswitch_post_beacon()` completes CSA after the first beacon on the new channel and notifies cfg80211. Cross-link MLO CSA handling parses per-STA profile subelements from the Basic Multi-Link element and can infer CSA abort/completion from RNR when a deactivated link no longer advertises CSA.

### Power save and QoS

Power-save eligibility depends on configured managed PS, broken AP state, association, lack of active AP probing, beacon availability, and AP STA authorization. `ieee80211_recalc_ps()` allows stack-managed PS only for a single running station vif and no AP vif; hardware dynamic PS support takes a different path. Dynamic PS work checks pending TX and queue stop reasons before entering PS and sends nullfunc when the stack must manage PS null frames.

WMM/TSPEC handling parses AP WMM params, validates AIFSN/CW ranges and complete AC records, applies regulatory limits, stores per-link `tx_conf`, and calls driver `conf_tx`. TSPEC admitted-time accounting can temporarily downgrade an AC to a lower non-ACM AC and restore it later through delayed work.

### Beacon, probe response, and management RX

`ieee80211_sta_rx_queued_mgmt()` dispatches beacon, probe response, auth, deauth, disassoc, assoc response, reassoc response, and CSA action frames. Link selection uses `rx_status->link_id` when valid. `ieee80211_sta_rx_queued_ext()` handles S1G beacons.

Probe responses update BSS info and cancel AP probing if they match the associated AP. Beacon handling is richer: it validates beacon frequency/channel context, handles the pre-association "need beacon" path, updates RSSI averages and CQM/RSSI events, resets beacon monitor and AP probing, parses only a canonical set of IEs via CRC filtering for steady-state updates, validates decrypted SSID, handles TIM-triggered PS-poll/nullfunc, updates P2P NoA, timing/DTIM, BSS info, CSA/cross-link CSA, BSS parameter change counts, WMM, ERP/BSS capability, TWT, bandwidth changes, operating mode notifications, power constraints, ML reconfiguration, advertised TTLM, and driver notifications.

Deauth/disassoc handling validates source/BSSID, routes non-AP-originated frames to TDLS disconnect handling, tears down association if from the current AP, and reports disconnect to cfg80211. Deauth during association abandons assoc data and forwards the frame to cfg80211.

### MLO reconfiguration and TTLM

MLO link removal is parsed from ML reconfiguration elements in beacons. `ieee80211_ml_reconfiguration()` records removed links and schedules `ieee80211_ml_reconf_work()` at the earliest advertised removal timeout. The worker removes links from active/valid/dormant sets, removes AP link STA entries, notifies cfg80211, or disconnects if no usable link remains.

Advertised TTLM parsing requires direction "both", all TIDs present, all TIDs mapping to the same nonzero link set, and optional switch timing. Scheduled switch work applies valid/dormant link changes shortly before AP switch time. Missing advertised TTLM restores default all-valid-link mapping when an advertised map was active.

Negotiated TTLM is initiated through `ieee80211_req_neg_ttlm()`, which validates MLO/AP support, masks against valid links, asks the driver via `drv_can_neg_ttlm()`, applies the mapping locally, sends a protected EHT TTLM request, and starts a short response timeout. Incoming requests are parsed into downlink/uplink maps, validated against valid links, accepted/rejected/suggested via the driver, and applied on accept. A rejected outgoing response or response timeout disconnects.

## Important State

- `sdata->u.mgd.auth_data` and `assoc_data` represent in-progress auth/assoc attempts, including AP address, BSS references, transaction expectations, tries, timeouts, FILS/SAE data, per-link BSS data, and MLO association link identity.
- `sdata->u.mgd.associated` gates most steady-state operations and cleanup paths.
- `sdata->u.mgd.timer` is the shared auth/assoc/probe timeout timer; `bcn_mon_timer` and `conn_mon_timer` drive beacon loss and idle probing.
- `sdata->u.mgd.flags` includes connection polling, MFP/control-port/UAPSD related state, nullfunc ACK state, and other managed station flags.
- Per-link managed state lives in `link->u.mgd`: BSSID, connection mode/settings, beacon availability, DTIM period, beacon CRC, RSSI EWMA counters, WMM/MU-EDCA parameter set counters, CSA state, TPE, P2P NoA index, TDLS channel switch restrictions, and WMM tracking disablement.
- `sdata->vif.valid_links`, `active_links`, `dormant_links`, `suspended_links`, `neg_ttlm`, and `sdata->u.mgd.ttlm_info` model MLO link availability and TID-to-link constraints.
- `sdata->vif.cfg` holds user/driver-facing association identity and MLO capabilities: AP address, SSID, AID, assoc flag, EML capabilities, MLD capabilities, and PS state.
- `link->conf` / `bss_conf` carries driver-facing BSS configuration: channel request, BSS pointer, beacon interval/rate/timing, DTIM, QoS, HE/EHT/UHR support, TWT, TPE, TX power constraints, CSA active flag, BSS parameter change counts, and P2P NoA.

## Dependencies

This chunk depends heavily on mac80211 internal structures and helpers from `ieee80211_i.h`, driver operations from `driver-ops.h`, rate helpers from `rate.h`, LED helpers from `led.h`, and FILS AEAD helpers from `fils_aead.h`. It calls cfg80211 for BSS references, channel definitions, RNR iteration, MLME notifications, association response/failure reporting, channel switch notifications, CQM events, MLO reconfiguration notifications, and EPCS state. It uses kernel facilities for timers, wiphy work/delayed/hrtimer work, RCU, skb allocation/building, CRC32, unaligned access, module params, and lockdep.

Driver dependencies include `drv_mgd_prepare_tx()`, `drv_mgd_complete_tx()`, `drv_pre_channel_switch()`, `drv_channel_switch()`, `drv_post_channel_switch()`, `drv_abort_channel_switch()`, `drv_channel_switch_rx_beacon()`, `drv_conf_tx()`, `drv_can_neg_ttlm()`, `drv_tx_frames_pending()`, `drv_sta_set_4addr()`, and `ieee80211_hw_config()`. Many paths are conditional on hardware flags such as `STRICT`, `REPORTS_TX_ACK_STATUS`, `PS_NULLFUNC_STACK`, `CONNECTION_MONITOR`, `SUPPORTS_PS`, `SUPPORTS_DYNAMIC_PS`, `CHANCTX_STA_CSA`, `TIMING_BEACON_ONLY`, and `DISALLOW_PUNCTURING`.

## Risks and Edge Cases

- Several paths intentionally tolerate broken APs unless `STRICT` is set: missing assoc response elements, bad VHT/HE MCS sets, all-zero HE basic MCS, invalid/odd HT/VHT operation data, and capability supersets in association requests.
- `run_again()` only advances the main timer earlier; callers must remember to requeue later timeouts after work runs. A missed `run_again()` could stall auth/assoc/probe retries.
- The shared station state machine relies on wiphy locking (`lockdep_assert_wiphy()` appears throughout). Paths touching RCU-protected BSS IEs, link pointers, or station link pointers must keep RCU lifetime rules; several functions copy BSS IEs before parsing outside the lock.
- Channel-mode negotiation repeatedly frees and reparses elements as the connection mode decreases. Any future mode extension must preserve the monotonic decrease property or risk nontermination.
- CSA handling explicitly distrusts unprotected public action frames but may temporarily block TX queues for quiet mode. CSA failure paths set `csa_active`/`blocked_tx` so disconnect cleanup knows not to transmit when TX is blocked.
- Beacon CRC filtering means most beacon updates are skipped unless selected IEs or tracked vendor attributes change. Any newly important beacon element must be added to `care_about_ies` or handled outside the CRC path.
- MLO cross-link CSA has a FIXME about incorrect timing; active links rely on their own beacons, but inactive link CSA timing can be approximate.
- TTLM handling disconnects on parse/apply failures and outgoing negotiated TTLM rejection/timeout. That is conservative but high-impact.
- `ieee80211_set_disassoc()` is broad cleanup code. Missed new per-link or per-vif state can leak across reconnects; this chunk already clears many MLO, TTLM, TPE, EPCS, PS, WMM, CSA, and AP power fields.
- The chunk ends before the full PM quiesce logic. Any suspend interaction with auth/assoc/associated state continues beyond line 8937.

## Unresolved Cross-Chunk References

- `ieee80211_mgd_quiesce()` begins at line 8925 and is incomplete in this chunk. Its behavior for in-progress auth/assoc and associated suspend/quiesce cleanup must be read from the next chunk.
- Later public APIs after line 8937 likely initialize or externally drive state touched here, including station setup/restart/stop, managed auth/assoc/deauth/disassoc entry points from cfg80211, RSSI report configuration, ML reconfiguration response processing, and EPCS action handling.
- Helper implementations used but not defined in this chunk include frame construction/parsing helpers, channel context management, STA allocation/state functions, TDLS teardown, SMPS recalculation, cfg80211 notification internals, FILS encryption/decryption, and HE/EHT/UHR capability conversion helpers.
- MLO add-link reconfiguration data (`sdata->u.mgd.reconf.add_links_data`) is consumed here in `ieee80211_assoc_config_link()` and reset in `ieee80211_ml_reconf_reset()`, but the flow that creates it is outside this line range.
