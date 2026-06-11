## `sources/bpf-next/net/mac80211/ethtool.c`
Purpose: mac80211’s `ethtool_ops` implementation for per-interface driver info, ring parameters, register metadata, and aggregated station/channel statistics exposed through `ethtool`.

Important symbols/configuration:
- `ieee80211_ethtool_ops` wires mac80211 into generic ethtool hooks.
- `ieee80211_set_ringparam()` and `ieee80211_get_ringparam()` translate netdev requests to driver callbacks `drv_set_ringparam()` / `drv_get_ringparam()`, rejecting unsupported `rx_mini_pending` and `rx_jumbo_pending`.
- `ieee80211_gstrings_sta_stats` and `STA_STATS_LEN` define the fixed mac80211 stats prefix.
- `ieee80211_get_sset_count()`, `ieee80211_get_strings()`, and `ieee80211_get_stats()` combine core mac80211 stats with driver-provided ethtool stats (`drv_get_et_*`).

Dependencies:
- Internal state from `ieee80211_i.h`, `sta_info.h`, `driver-ops.h`.
- cfg80211/netdev state via `dev->ieee80211_ptr->wiphy`, `station_info`, `survey_info`.
- Driver hooks are required for ring params, survey walks, and extra stats.

Integration role:
- For station mode, stats focus on the associated BSS STA via `sta_info_get_bss()`.
- For other interface types, stats aggregate across `local->sta_list` entries belonging to the device.
- Survey data appends channel frequency/noise/airtime counters after per-STA counters, then driver-specific counters are appended after `STA_STATS_LEN`.

Risks:
- The non-station path resets `i = 0` for each station, so counters are accumulated only into the same prefix slots; that is intentional aggregation, but `tx_handlers_drop` is re-written per station rather than summed.
- `signal`/`noise` values are cast to `u8` and stored in `u64`; negative dBm values become wrapped unsigned representations.
- Survey lookup linearly iterates `drv_get_survey()` until matching `survey.channel`, so behavior depends on driver survey ordering/completeness.

Study notes:
- The `guard(wiphy)(...)` pattern shows these paths require wiphy serialization around driver/mac80211 state access.
- `get_regs_len()`/`get_regs()` are effectively stubs: only `hw_version` is reported, with no register dump body.

## `sources/bpf-next/net/mac80211/fils_aead.c`
Purpose: implements FILS AES-SIV protection for association request/response payload regions, specifically encrypting/decrypting bytes after the FILS Session element.

Important symbols/configuration:
- `gf_mulx()` performs GF(2^128) doubling on a 16-byte block.
- `aes_s2v()` computes the RFC5297-style synthetic IV using AES-CMAC over AAD vectors and plaintext.
- `aes_siv_encrypt()` / `aes_siv_decrypt()` split the KEK into `K1 || K2`, using `K1` for S2V and `K2` for `ctr(aes)`.
- Public entry points:
  - `fils_encrypt_assoc_req(struct sk_buff *skb, struct ieee80211_mgd_assoc_data *assoc_data)`
  - `fils_decrypt_assoc_resp(struct ieee80211_sub_if_data *sdata, u8 *frame, size_t *frame_len, struct ieee80211_mgd_assoc_data *assoc_data)`

Dependencies:
- Kernel crypto APIs: AES-CMAC helpers, skcipher CTR-AES, scatterlists.
- Management-frame layouts from `struct ieee80211_mgmt`.
- Association context from `ieee80211_mgd_assoc_data`, especially `fils_nonces`, `fils_kek`, `fils_kek_len`.
- `cfg80211_find_ext_elem()` to locate the FILS Session extended element.

Integration role:
- Builds AAD from MAC addresses, FILS nonces, and the unencrypted prefix of the (Re)Association frame through the FILS Session element.
- Request path grows the skb by `AES_BLOCK_SIZE` for the prepended synthetic IV.
- Response path decrypts in-place and shortens `*frame_len` by one block after successful authentication.

Risks:
- `aes_siv_decrypt()` assumes `iv_c_len >= AES_BLOCK_SIZE`; callers must validate first, and `fils_decrypt_assoc_resp()` does.
- Integrity check uses `memcmp()` rather than a constant-time comparison, which may be acceptable in kernel frame processing but is worth noting.
- The AAD ordering differs intentionally between request and response; mistakes in caller-side nonce/address setup would break interop.

Study notes:
- The comment “addr[] and len[] needs to have one extra slot at the end” is important: plaintext/output is appended as the final S2V element.
- CTR IV masking (`v[8] &= 0x7f; v[12] &= 0x7f`) follows AES-SIV counter construction requirements.

## `sources/bpf-next/net/mac80211/fils_aead.h`
Purpose: narrow public header for FILS AEAD helpers used by mac80211 association code.

Important symbols/configuration:
- Declares only:
  - `fils_encrypt_assoc_req(...)`
  - `fils_decrypt_assoc_resp(...)`

Dependencies:
- Relies on forward visibility of `struct sk_buff`, `struct ieee80211_sub_if_data`, and `struct ieee80211_mgd_assoc_data` from including contexts.

Integration role:
- Serves as the interface boundary between FILS AEAD implementation and MLME/association handling code elsewhere in mac80211.

Risks:
- No local type includes or inline documentation beyond function names, so correct use depends on callers already understanding frame layout and FILS state requirements.

Study notes:
- This header is intentionally minimal; almost all behavioral detail lives in `fils_aead.c`.

## `sources/bpf-next/net/mac80211/he.c`
Purpose: parses and applies 802.11ax/HE peer capabilities and operation data, plus manages runtime RX OMI bandwidth transitions.

Important symbols/configuration:
- `ieee80211_update_from_he_6ghz_capa()` derives `smps_mode`, max A-MSDU length, aggregate recalculation, and stores `he_6ghz_capa`.
- `ieee80211_he_mcs_disable()` marks all 8 NSS 2-bit fields as `IEEE80211_HE_MCS_NOT_SUPPORTED`.
- `ieee80211_he_mcs_intersection()` intersects local and peer HE RX/TX MCS maps per NSS.
- `_ieee80211_he_cap_ie_to_sta_he_cap()` is the main parser/intersector for HE capabilities, including optional PPE thresholds and 160/80+80 handling.
- `ieee80211_he_cap_ie_to_sta_he_cap()` selects local interface HE capability via `ieee80211_get_he_iftype_cap_vif()`.
- `ieee80211_he_op_ie_to_bss_conf()` and `ieee80211_he_spr_ie_to_bss_conf()` copy HE operation / spatial reuse parameters into `vif->bss_conf`.
- `ieee80211_prepare_rx_omi_bw()` / `ieee80211_finalize_rx_omi_bw()` are exported and implement a two-phase RX OMI bandwidth update protocol.

Dependencies:
- Internal station/link state in `ieee80211_i.h`.
- Rate control via `rate_control_rate_update()`.
- Channel-context recalculation via `ieee80211_recalc_chanctx_min_def()`.
- HE field-size helpers like `ieee80211_he_mcs_nss_size()` and `ieee80211_he_ppe_size()` are assumed external.

Integration role:
- Converts raw HE IEs into `link_sta->pub->he_cap`, `bandwidth`, and `cur_max_bandwidth`.
- 6 GHz capability handling affects both station power-save mode and aggregation sizing.
- OMI functions synchronize station bandwidth state across rate control and channel-context constraints.

Risks:
- Capability parsing silently returns on malformed/truncated lengths; callers need to tolerate absent HE state.
- OMI update APIs require paired usage and invariant maintenance across `rx_omi_bw_tx`, `rx_omi_bw_rx`, and `rx_omi_bw_staging`; violations hit `WARN_ON` and abort updates.
- The NAN/NAN_DATA special cases mean some bandwidth fields are treated differently; misuse outside those assumptions could skew rate logic.

Study notes:
- The 160 MHz and 80+80 MHz paths explicitly clear peer advertized support when unsupported locally, not just the MCS subfields.
- The exported OMI helpers stage asymmetric updates: narrowing updates rate control first, widening updates channel context later in `finalize`.

## `sources/bpf-next/net/mac80211/ht.c`
Purpose: handles 802.11n/HT capability negotiation, HT override application, BA session lifecycle, SMPS action transmission, and channel-width notifications.

Important symbols/configuration:
- `ieee80211_apply_htcap_overrides()` applies per-interface user-configured overrides from `sdata->u.mgd` or `sdata->u.ibss`.
- `ieee80211_ht_cap_ie_to_sta_ht_cap()` merges peer HT IE with local capabilities into `link_sta->pub->ht_cap`, `bandwidth`, `cur_max_bandwidth`, `smps_mode`, and `agg.max_amsdu_len`.
- BA/session control:
  - `ieee80211_sta_tear_down_BA_sessions()`
  - `ieee80211_ba_session_work()`
  - `ieee80211_send_delba()`
  - `ieee80211_process_delba()`
- SMPS control:
  - `ieee80211_smps_mode_to_smps_mode()`
  - `ieee80211_send_smps_action()`
  - `ieee80211_request_smps()`
- `ieee80211_ht_handle_chanwidth_notif()` updates peer bandwidth and notifies cfg80211/rate control after HT operating mode changes.

Dependencies:
- `ieee80211_i.h` for interface/link/station data and helper prototypes.
- `rate.h` and rate control callbacks.
- Many low-level BA helpers (`__ieee80211_*_ba_session`, `ieee80211_assign_tid_tx`, `ieee80211_tx_ba_session_handle_start`) are external.

Integration role:
- HT IE parsing feeds station capability state used by rate control and later VHT/HE bandwidth logic.
- BA worker bridges driver/offload events, software timers, TXQ fragment state, and callback sequencing.
- SMPS requests are queued as `wiphy_work` against managed links.

Risks:
- `ieee80211_ht_cap_ie_to_sta_ht_cap()` uses current link channel width to bound effective RX bandwidth; wrong `link_conf` state would distort negotiated bandwidth.
- BA session worker has delicate locking/order: `sta->lock`, `fq->lock`, `synchronize_net()`, and requeueing when fragments are in flight.
- In `ieee80211_sta_tear_down_BA_sessions()`, cleanup behavior differs for `AGG_STOP_DESTROY_STA`; this path assumes pending stop callbacks may still need manual completion.

Study notes:
- Override handling is asymmetric: some fields only allow disabling, some enabling, and AMPDU tuning allows reducing factor or increasing density.
- `ieee80211_send_smps_action()` encodes both `link_id` and `smps` into `info->status_data`, indicating later TX status processing depends on that packed format.

## `sources/bpf-next/net/mac80211/ibss.c`
Purpose: full IBSS/ad-hoc mode implementation: join/create/merge/disconnect logic, beacon/probe-response generation, peer STA tracking, CSA handling, and management-frame processing.

Important symbols/configuration:
- Timing/constants:
  - `IEEE80211_SCAN_INTERVAL`
  - `IEEE80211_IBSS_JOIN_TIMEOUT`
  - `IEEE80211_IBSS_MERGE_INTERVAL`
  - inactivity limits and `IEEE80211_IBSS_MAX_STA_ENTRIES`
- Beacon/probe response generation:
  - `ieee80211_ibss_build_presp()`
  - `ieee80211_ibss_csa_beacon()`
- Join/create/disconnect flow:
  - `__ieee80211_sta_join_ibss()`
  - `ieee80211_sta_join_ibss()`
  - `ieee80211_sta_create_ibss()`
  - `ieee80211_ibss_disconnect()`
  - `ieee80211_ibss_join()` / `ieee80211_ibss_leave()`
- Peer handling:
  - `ieee80211_ibss_add_sta()`
  - `ieee80211_ibss_finish_sta()`
  - `ieee80211_ibss_rx_no_sta()`
  - `ieee80211_ibss_sta_expire()`
- State machine/work:
  - `ieee80211_ibss_work()`
  - `ieee80211_sta_find_ibss()`
  - `ieee80211_sta_merge_ibss()`
  - timer/work setup helpers
- CSA processing:
  - `ieee80211_ibss_process_chanswitch()`
  - `ieee80211_ibss_finish_csa()`
  - `ieee80211_csa_connection_drop_work()`

Dependencies:
- Heavy use of cfg80211/mac80211 helpers for channel legality, DFS, scan requests, BSS database, beacon IE builders, HT/VHT parsing, and rate control.
- State definitions from `ieee80211_i.h`, especially `struct ieee80211_if_ibss`.
- Driver hooks `drv_join_ibss()`, `drv_leave_ibss()`, `drv_reset_tsf()`, `drv_tx_last_beacon()`.

Integration role:
- Owns the ad-hoc MLME state machine (`SEARCH` vs `JOINED`) and drives scans, channel acquisition, beacon enablement, and cfg80211 notifications.
- Builds outgoing IBSS beacon/probe-response templates including optional HT/VHT IEs and WMM info.
- Tracks peers through `sta_info`, including incomplete station staging for frames received before full insertion.

Risks:
- Several paths mutate shared state under wiphy/RCU/spinlock discipline; correctness depends on lock ordering and `synchronize_net()` / `synchronize_rcu()` barriers.
- `ieee80211_ibss_finish_csa()` directly rewrites `cbss->channel` with a comment noting this is questionable cfg80211 data mutation.
- `ieee80211_ibss_join()` duplicates `params->ie` into `sdata->u.ibss.ie` without freeing any previous buffer here; correctness relies on join/leave lifecycle discipline.
- Channel-switch support intentionally disconnects on unsupported/incompatible announcements rather than partially adapting.

Study notes:
- Merge logic prefers the IBSS whose beacon TSF is ahead of the local TSF.
- `ieee80211_ibss_build_presp()` conditionally downgrades HT/VHT inclusion based on `chandef->width`, so width selection directly shapes transmitted capabilities.
- `ieee80211_update_sta_info()` is the key place where received beacon/probe data refreshes peer rates, WME, HT, VHT, and rate control state.

## `sources/bpf-next/net/mac80211/ieee80211_i.h`
Purpose: central private mac80211 internal header. It defines core internal structs, enums, inline helpers, state machines, and cross-module function prototypes used throughout the provided sources.

Important symbols/configuration:
- Global/internal constants: buffer limits, encryption head/tailroom, queue-stop reasons, scan flags/states, status-data encoding, feature masks.
- Core structs used directly by this work item:
  - `struct ieee80211_local`
  - `struct ieee80211_sub_if_data`
  - `struct ieee80211_if_ibss`
  - `struct ieee80211_if_managed`
  - `struct ieee80211_link_data`
  - `struct beacon_data`
  - `struct ieee80211_bss`
  - `struct ieee80211_mgd_assoc_data`
  - `struct ieee802_11_elems`
- Key inline helpers/macros:
  - `IEEE80211_DEV_TO_SUB_IF()`, `IEEE80211_WDEV_TO_SUB_IF()`
  - `sdata_dereference()`
  - `for_each_sdata_link`, `for_each_link_data`, RCU variants
  - `ieee80211_tx_skb()`, `ieee80211_mgmt_ba()`
  - queue stop/wake wrappers
- Relevant prototypes exposed to the implementation files:
  - ethtool ops extern
  - HT/HE/VHT conversion and BA helpers
  - IBSS join/work/CSA helpers
  - channel-switch parsing and execution
  - scan/BSS update and IE build helpers

Dependencies:
- Pulls in Linux kernel, cfg80211, and net/mac80211 public headers plus internal mac80211 headers (`key.h`, `sta_info.h`, `debug.h`, `drop.h`).
- Serves as the private ABI between mac80211 translation units.

Integration role:
- Supplies the data layouts and API contracts that make the other files work:
  - `ethtool.c` relies on `struct ieee80211_sub_if_data`, `tx_handlers_drop`, `extern ieee80211_ethtool_ops`.
  - `fils_aead.c` relies on `struct ieee80211_mgd_assoc_data`.
  - `he.c` and `ht.c` rely on link/station bandwidth, SMPS, and BA-related fields/prototypes.
  - `ibss.c` relies heavily on `struct ieee80211_if_ibss`, work/timer members, and helper declarations.

Risks:
- This header is large and highly coupled; small field or prototype changes can ripple across many translation units.
- Many helpers assume specific locking contexts (`RCU`, wiphy mutex, queue locks); misuse is easy because contracts are documented mainly by naming/comments.
- Internal packed/status encodings such as `enum ieee80211_status_data` and `info->status_data` consumers create implicit ABI-like dependencies inside mac80211.

Study notes:
- `struct ieee80211_if_ibss` exactly matches the state manipulated in `ibss.c`: timer, CSA drop work, fixed-bssid/channel flags, custom IE buffer, HT override storage, incomplete station list, and `SEARCH/JOINED` state.
- `struct ieee80211_mgd_assoc_data` contains all FILS material used by `fils_aead.c`: `fils_nonces`, `fils_kek`, and `fils_kek_len`.
- The header clearly separates public mac80211-facing state (`struct ieee80211_vif`, `struct ieee80211_sta`) from internal wrappers (`sdata`, `link`, `sta_info`).
