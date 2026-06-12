# Chunk Research: chunk_97a19a0786f0_0002

Source path: `sources/linux/net/mac80211/mlme.c`
Line range: 8938-11325

## Scope

This chunk covers the managed STA MLME connection-control tail in `net/mac80211/mlme.c`. It starts inside `ieee80211_mgd_quiesce()` under `CONFIG_PM`, then covers STA restart/setup helpers, authentication and association entry points, local deauth/disassoc/stop handling, CQM/RSSI notification exports, MLO link reconfiguration request/response handling, and EPCS enable/teardown handling.

The range ends at the end of `ieee80211_process_epcs_teardown()`. It does not include the earlier beacon monitoring, authentication frame transmission, association response processing, link setup internals, or later file-level code, so several helpers invoked here are cross-chunk dependencies.

## APIs And Entry Points

- `ieee80211_mgd_quiesce()` is partially visible from line 8938. It handles suspend-time cleanup of in-flight authentication/association state and forces deauthentication if a connection slipped in during suspend.
- `ieee80211_sta_restart()` handles resume/hardware-restart disconnect requests via `IEEE80211_SDATA_DISCONNECT_RESUME` and `IEEE80211_SDATA_DISCONNECT_HW_RESTART`.
- `ieee80211_sta_setup_sdata()` initializes managed-interface work items, timers, power-save/U-APSD defaults, TDLS teardown state, and multicast sequence tracking.
- `ieee80211_mgd_setup_link()` initializes per-link managed state: BSSID storage binding, SMPS defaults/work, CSA switch work, TPE clearing, and link-local address selection from association/reconfiguration data or a random address.
- `ieee80211_mlme_notify_scan_completed()` restarts STA timers on running interfaces after scan completion.
- `ieee80211_mgd_auth()` is the cfg80211/mac80211 authentication hook. It translates nl80211 auth types, builds `ieee80211_mgd_auth_data`, prepares AP STA/link/channel state, starts authentication, and takes a BSS reference on success.
- `ieee80211_mgd_assoc()` is the association hook. It builds `ieee80211_mgd_assoc_data`, validates BSS/MLD constraints, prepares per-link connection modes/capabilities, configures association flags, calls connection preparation, and schedules MLME progress.
- `ieee80211_mgd_deauth()` and `ieee80211_mgd_disassoc()` implement local deauthentication/disassociation requests for in-progress auth, in-progress assoc, or established connection state.
- `ieee80211_mgd_stop_link()` and `ieee80211_mgd_stop()` cancel managed work and free pending auth/assoc/TDLS/association-IE state.
- `ieee80211_cqm_rssi_notify()`, `ieee80211_cqm_beacon_loss_notify()`, `ieee80211_enable_rssi_reports()`, and `ieee80211_disable_rssi_reports()` are exported driver-facing APIs that bridge mac80211 events/configuration to cfg80211 or internal managed RSSI thresholds.
- `ieee80211_process_ml_reconf_resp()` consumes protected EHT MLO link reconfiguration responses.
- `ieee80211_mgd_assoc_ml_reconf()` is the cfg80211-triggered MLO link reconfiguration request path for adding/removing links.
- `ieee80211_mgd_set_epcs()`, `ieee80211_process_epcs_ena_resp()`, and `ieee80211_process_epcs_teardown()` handle EPCS enable request, response parsing, and teardown.

Static helper APIs in this chunk include SMPS work wrappers, MLO reconf timeout work, connection preparation, CSA detection in BSS IEs, userspace selector parsing, association-link setup, AP HT/VHT capability extraction, MLD extended capability detection, ML reconf request frame construction, EPCS support checks, and ML EPCS subelement parsing.

## Control Flow

Suspend/restart flow begins with quiesce cleanup. If `auth_data` or `assoc_data` exists, the code sends/reports a deauth frame, destroys pending state, and reports the MLME management frame to cfg80211. If association completed during the suspend race window and WoWLAN is not active, it synthesizes a deauth request and routes it through `ieee80211_mgd_deauth()`. Restart later checks driver-set disconnect flags and calls `ieee80211_sta_connection_lost()`.

Authentication flow in `ieee80211_mgd_auth()` maps `req->auth_type` to a WLAN auth algorithm, rejects unsupported/FIPS-disallowed cases, rejects auth while an association is active, and rejects BSSes with CSA/ECSA in progress. It allocates a variable-sized `auth_data`, copies AP MLD/BSSID, auth transaction/status payload, optional IEs, optional WEP/shared key material, and userspace selectors. Continuation of SAE/EPPKE auth can preserve peer-confirmed state and mark the STA authenticated before sending the next auth frame. If already associated, the old connection is torn down locally. The flow then determines STA mode, calls `ieee80211_prep_connection()`, logs the selected local address, invokes `ieee80211_auth()`, and refs the BSS on success.

Association flow in `ieee80211_mgd_assoc()` allocates `assoc_data` sized for the common request IE plus per-link STA-profile elements. It rejects BSSes undergoing CSA, extracts SSID from BSS IEs, records AP MLD address or BSSID, and conditionally includes extended MLD capabilities only in strict mode or when the AP advertised the corresponding field. If currently associated, it locally disconnects first. For MLO requests it rejects legacy disable flags, non-WMM links, S1G links, and links whose negotiated mode is below EHT; for non-MLO it handles S1G, WMM, 6 GHz mandatory HE/HT constraints, and a single link. It copies HT/VHT/S1G masks, FILS data, MFP/RRM/control-port policy, U-APSD state, SSID, and AP address, then sets `ifmgd->assoc_data`, validates non-association links with `ieee80211_prep_channel()`, calls `ieee80211_prep_connection()` for the association link, optionally waits for a beacon when the hardware needs DTIM before association, schedules MLME work with `run_again()`, and destroys matching auth state after association begins.

`ieee80211_prep_connection()` is the shared auth/assoc setup path. It normalizes MLO versus non-MLO link IDs, optionally reuses an existing AP STA for association, creates the vif link set, allocates STA/link STA state if needed, initializes link STA parameters from the BSS, stores BSSID/timing/DTIM data, prepares channel/context/rate settings, notifies drivers of BSSID/basic-rate/beacon-interval changes, inserts the STA entry, and cancels scans that could interfere with connection. Its error path releases channels, destroys temporary MLO STA state when needed, and resets vif links.

Local disconnect flows are state-sensitive. `ieee80211_mgd_deauth()` first matches pending auth, then pending assoc, then established association, preparing driver TX around pending MLME frames for auth/assoc aborts. `ieee80211_mgd_disassoc()` only accepts a matching established AP address and sends a disassociation frame through `ieee80211_set_disassoc()`.

MLO reconfiguration request flow validates MLD/reconfiguration support and excludes concurrent operations. It prepares add-link metadata, validates EHT/WMM/non-S1G constraints and U-APSD compatibility, pre-validates channels, removes links locally before frame exchange when requested, builds a protected EHT link reconfiguration action frame, transmits it, records pending `added_links`, `removed_links`, and `add_links_data`, then arms a short association timeout. Response flow checks MLD state, action length, dialog token, and pending changed links; validates that every changed link appears once; treats failed removal as fatal; drops failed additions from the pending mask; consumes group key data; allocates/activates added STA links; configures link channel/association/QoS state; notifies driver/cfg80211; resets reconf state; or disconnects on malformed/inconsistent responses.

EPCS flow requires an MLD where every valid link advertises EPCS support. Enabling sends a protected EHT EPCS enable request with a dialog token; disabling sends teardown and immediately updates local state. Enable responses validate token/status, parse action-frame IEs, process per-link ML EPCS WMM parameters, notify QoS changes, and mark EPCS enabled. Teardown indications clear EPCS if currently enabled.

## State And Data

Primary mutable state is held in `struct ieee80211_sub_if_data`, `struct ieee80211_if_managed`, `struct ieee80211_link_data`, `struct ieee80211_vif`, and AP `sta_info`/`link_sta_info` objects.

Connection-progress state includes `ifmgd->auth_data`, `ifmgd->assoc_data`, `ifmgd->associated`, `sdata->vif.cfg.ap_addr`, per-link `link->u.mgd.conn`, `link->u.mgd.bssid`, `link->conf->addr`, BSS timing fields, DTIM/beacon flags, and pending timers/work. Auth/assoc allocation stores variable-length request IEs inline, so `ie_pos` advances through common and per-link element storage.

Capability and policy state includes userspace membership selectors, HT/VHT/S1G capability masks, MFP/RRM/control-port flags, U-APSD enablement and queue/SP length, SMPS requested/current mode, power-save thresholds, EPCS flags/dialog token, and MLO reconfiguration masks.

MLO link state is represented by `sdata->vif.valid_links`, `active_links`, `dormant_links`, per-link `bss` pointers in assoc/reconf data, per-link random/local addresses, and AP link STA allocations. Link removal can change active links before `valid_links` changes to keep at least one usable non-dormant link.

The code relies on wiphy serialization: many entry points assert or assume the wiphy mutex, use `sdata_dereference()`/`rcu_dereference()` for protected link/BSS IE access, and cancel work through wiphy work APIs.

## Dependencies

This chunk depends heavily on cfg80211 request/notification contracts: `cfg80211_auth_request`, `cfg80211_assoc_request`, `cfg80211_deauth_request`, `cfg80211_disassoc_request`, `cfg80211_ml_reconf_req`, `cfg80211_mlo_reconf_done_data`, `cfg80211_ref_bss()`, `cfg80211_tx_mlme_mgmt()`, `cfg80211_cqm_*_notify()`, `cfg80211_links_removed()`, and `cfg80211_mlo_reconf_add_done()`.

It depends on mac80211 internals for STA/link lifecycle and driver notifications: `sta_info_alloc*()`, `sta_info_insert()`, `sta_info_get()`, `sta_info_destroy_addr()`, `ieee80211_sta_allocate_link()`, `ieee80211_sta_activate_link()`, `ieee80211_sta_remove_link()`, `ieee80211_vif_set_links()`, `ieee80211_set_active_links()`, `ieee80211_link_info_change_notify()`, `ieee80211_vif_cfg_change_notify()`, `ieee80211_recalc_ps*()`, `ieee80211_recalc_smps()`, and driver prepare/complete TX hooks.

IE parsing/building dependencies include `ieee80211_bss_get_elem()`, `cfg80211_find_elem()`, `cfg80211_find_ext_elem()`, `for_each_element_extid()`, `for_each_mle_subelement()`, `cfg80211_defragment_element()`, `ieee802_11_parse_elems()`, `ieee80211_get_dtim()`, `ieee80211_mle_type_ok()`, `ieee80211_add_link_elems()`, `ieee80211_add_wmm_info_ie()`, and `ieee80211_fragment_element()`.

Hardware/feature dependencies include `ieee80211_hw_check()` flags such as `STRICT`, `TIMING_BEACON_ONLY`, `NEED_DTIM_BEFORE_ASSOC`, `PS_NULLFUNC_STACK`, and `CONNECTION_MONITOR`; wiphy dynamic SMPS support; iftype extended capabilities for EML/MLD fields; per-band HT/VHT support; and AP BSS flags such as WMM, U-APSD, corrupt beacon/probe data, CSA/ECSA, and EPCS support.

## Risks And Edge Cases

- The chunk starts mid-function at line 8938, so the exact entry condition and local declarations for `ieee80211_mgd_quiesce()` are only partly visible.
- `ieee80211_prep_connection()` resets vif links to zero on several failures. Callers must only enter it after setting auth/assoc state such that the cleanup path is valid.
- MLO auth/assoc setup warns and fails if valid or active links already exist when no AP STA is being reused; incorrect caller sequencing can trigger link-state destruction.
- BSS IE access assumes cfg80211-provided structures are consistent. Some paths dereference fallback `proberesp_ies` after beacon IEs are absent, relying on surrounding BSS invariants.
- CSA/ECSA detection ignores zero-count switches and switches to the current channel without quiet mode; probe-response ECSA can also be ignored when marked stuck. This avoids false rejection but may permit connection during ambiguous AP channel-switch state.
- Authentication continuation is subtle: SAE preserves `peer_confirmed`, SAE/EPPKE can mark the STA authenticated based on transaction numbers, and auth data destruction takes a `cont_auth` flag that changes cleanup behavior.
- Association data owns copied common/per-link IEs, but MLO reconf add-link data stores `req->add_links[link_id].elems` by pointer. Lifetime must be guaranteed by the request/reconfiguration flow until the transmitted frame is built and pending data is no longer needed.
- MLO link removal is applied locally before the AP response. If the AP rejects removal, the response handler disconnects because local state has already been changed.
- MLO add-link response parsing requires group key data whenever additions remain, but the data is skipped for userspace processing; coordination with cfg80211/userspace is external to this chunk.
- `ieee80211_build_ml_reconf_req()` precomputes SKB size from helper size estimates and then appends fragmented elements. Size-estimate correctness is critical because the builder uses direct `skb_put*()` calls.
- EPCS enable response length is not explicitly checked in this chunk before reading dialog token/status and computing `ies_len`; callers must ensure action-frame minimum length validation before this function is reached.
- RSSI thresholds are scaled by a hard-coded factor of 16 to match the averaging algorithm. Any external change to the averaging scale requires matching updates here.
- Several work/timer cancellation paths stop visible work items but rely on other disconnect helpers for complete state cleanup. Cross-chunk teardown ordering matters.

## Unresolved Cross-Chunk References

- The start of `ieee80211_mgd_quiesce()` and the monitor/timer helpers immediately before line 8938 are outside this chunk.
- Definitions and cleanup semantics for `ieee80211_destroy_auth_data()`, `ieee80211_destroy_assoc_data()`, `ieee80211_set_disassoc()`, `ieee80211_report_disconnect()`, `ieee80211_sta_connection_lost()`, and `__ieee80211_disconnect()` are outside this range.
- The frame-construction/transmission details for authentication and association, including `ieee80211_auth()`, association request generation, response processing, and `run_again()` work handling, are not visible here.
- Capability negotiation helpers such as `ieee80211_determine_our_sta_mode_auth()`, `ieee80211_determine_our_sta_mode_assoc()`, `ieee80211_determine_our_sta_mode()`, `ieee80211_prep_channel()`, `ieee80211_mgd_setup_link_sta()`, and `ieee80211_assoc_config_link()` are invoked but not defined in this chunk.
- MLO reconf reset/timeout interactions depend on `ieee80211_ml_reconf_reset()` and the hrtimer/work path initialized earlier/later outside this range.
- EPCS state transitions depend on `ieee80211_epcs_teardown()` and `ieee80211_epcs_changed()`, whose full effects are not visible here.
- The cfg80211/mac80211 callers are needed to confirm length validation before `ieee80211_process_epcs_ena_resp()` and `ieee80211_process_epcs_teardown()`.
