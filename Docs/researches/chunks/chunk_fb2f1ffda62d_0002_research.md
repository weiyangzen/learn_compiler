# Chunk Research: chunk_fb2f1ffda62d_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/fw.c`
Line range: 9121-11346

## Scope

This chunk covers the tail of hardware scan support, a large block of firmware H2C command builders, and the firmware-loaded RFE transmit-power table loaders.

The hardware scan portion starts after a cross-chunk helper call to `rtw89_hw_scan_update_link_beacon_noa()` and defines scan start, completion, abort, connected-state probing, and scan offload command setup. The command-builder portion serializes test, packet-drop, Wake-on-WLAN, FW IPS, AOAC report request, MCC, MRC, AP information, and MLO link configuration commands into H2C skbs. The final portion validates firmware-provided transmit-power/RFE table entries, loads them into driver arrays, and overlays firmware RFE data on top of initial chip RFE parameters.

## APIs And Entry Points

- `rtw89_hw_scan_start()` initializes `rtwdev->scan_info`, chooses the scan MAC address, calls prehandle logic, stops queues, adjusts RX filtering, pauses channel contexts, suspends DIG, and updates MCC beacon/NoA state when needed.
- `rtw89_hw_scan_complete()` wraps completion work in a channel-context callback so scan cleanup happens after channel setting but before entity-mode progress. Its callback restores RX filters, completes mac80211 scan state, wakes queues, resumes RX sync/beacon/DIG state, cleans scan state, and clears MCC beacon/NoA scan updates.
- `rtw89_hw_scan_abort()` marks `scan_info.abort`, sends a scan-offload stop, then forces scan completion with `aborted = true`.
- `rtw89_hw_scan_offload()` builds `struct rtw89_scan_option`, optionally asks the chip MAC generation implementation to add a channel list, and calls `rtw89_mac_scan_offload()`.
- `rtw89_fw_h2c_trigger_cpu_exception()` selects one of two firmware crash trigger encodings based on firmware features and sends a TEST-class CPU exception H2C.
- `rtw89_fw_h2c_pkt_drop()` serializes packet-drop selectors and role/macid/band fields into a MAC FW offload H2C.
- WoW-related H2C builders include `rtw89_fw_h2c_keep_alive()`, `rtw89_fw_h2c_arp_offload()`, `rtw89_fw_h2c_disconnect_detect()`, `rtw89_fw_h2c_cfg_pno()`, `rtw89_fw_h2c_wow_global()`, `rtw89_fw_h2c_wow_wakeup_ctrl()`, `rtw89_fw_h2c_wow_cam_update()`, `rtw89_fw_h2c_wow_cam_update_v1()`, `rtw89_fw_h2c_wow_gtk_ofld()`, and `rtw89_fw_h2c_wow_request_aoac()`.
- Power-save/MAC coordination H2Cs include `rtw89_fw_h2c_fwips()`, `rtw89_fw_h2c_ap_info_refcount()`, and `rtw89_fw_h2c_mlo_link_cfg()`.
- MCC H2C builders include add/start/stop/delete/reset group, request TSF, MACID bitmap update, sync, and set-duration APIs.
- MRC H2C builders include add/start/delete/request TSF/update bitmap/sync/update duration APIs.
- RFE table entry validators and loaders are mostly static helpers. The exported chunk-level RFE entry point is `rtw89_load_rfe_data_from_fw()`, which returns either the initial RFE parameter pointer or the firmware-backed replacement in `rtwdev->rfe_data`.
- `rtw89_fw_h2c_wow_cam_update()` and `rtw89_fw_h2c_wow_cam_update_v1()` are exported with `EXPORT_SYMBOL`, so modules outside this compilation unit can call the WoW CAM update formats.

## Control Flow

Hardware scan start follows a stateful setup sequence. It snapshots the current operating channel into `scan_info.op_chan`, records whether any VIF link has a nonzero BSSID, records the scanning link, resets abort/delay, and stores scan IEs/request pointers in the scanning `rtw89_vif`. It then derives the source address from random scan flags, MLD vif address, or link MAC address. After `rtw89_hw_scan_prehandle()` succeeds, it stops mac80211 queues, disables port RX sync, tells core scan logic that hardware scan is starting, relaxes RX filtering for beacon/broadcast/A1-match handling, pauses channel contexts, suspends DIG, and if already in MCC mode programs beacon/NoA updates.

Scan completion is deliberately sequenced through `rtw89_chanctx_proceed()`. The local callback restores `hal.rx_fltr`, calls `rtw89_core_scan_complete()`, notifies mac80211 with `ieee80211_scan_completed()`, wakes queues, restores RX sync and AP beacon state, resumes DIG, cleans scan resources, and then clears MCC NoA/beacon scan decorations.

Most H2C functions have a common pattern: allocate an skb with `rtw89_fw_h2c_alloc_skb_with_hdr()`, extend it with `skb_put()`, fill payload fields using either `le32_encode_bits()` into typed structs or `RTW89_SET_*` helper macros into raw skb data, attach the H2C header with `rtw89_h2c_pkt_set_hdr()`, and send with `rtw89_h2c_tx()`. On send failure they log and free the skb. The wait-capable commands instead call `rtw89_h2c_tx_and_wait()`.

`rtw89_h2c_tx_and_wait()` prepares a wait condition, sends the skb, maps send failure to `-EBUSY`, and returns an evaluated wait result. If SER handling is already active, it returns the special positive value `1` through the wait evaluator because the normal completion is considered unreachable by design.

MCC commands compute wait conditions with `RTW89_MCC_WAIT_COND(group, func)`, MRC commands use `RTW89_MRC_WAIT_COND(sch_idx, func)` or the fixed request-TSF condition, and MLO link config uses `RTW89_MLO_WAIT_COND(macid, H2C_FUNC_MLO_LINK_CFG)`. TSF request commands copy their result from `wait->data.buf` after the wait succeeds.

RFE loading is table-driven. `rtw89_for_each_in_txpwr_conf()` iterates firmware table entries by `conf->ent_sz`; each entry is copied into a local struct up to the available entry size, then `__fw_txpwr_entry_acceptable()` requires any trailing bytes in a larger firmware entry to be zero. Valid entries populate by-rate tables, per-band power-limit arrays, RU power-limit arrays, and transmit-shape limit arrays. `rtw89_load_rfe_data_from_fw()` conditionally loads each available firmware table and wires the resulting arrays into `struct rtw89_rfe_parms`.

## State And Data Effects

- `rtwdev->scan_info` is mutated for scan state: `op_chan`, `extra_op`, `connected`, `scanning_vif`, `abort`, and `delay`.
- `rtw89_hw_scan_set_extra_op_info()` writes `scan_info.extra_op` from another active VIF link when firmware supports `SCAN_OFFLOAD_EXTRA_OP`. Only the first non-scanning active VIF with a designated link is captured.
- `rtwvif->scan_ies` and `rtwvif->scan_req` are set during scan start and are expected to be cleared by cleanup outside this visible range.
- MAC/hardware-visible state is changed through RX filter programming, RX sync configuration, AP beacon enabling, queue stop/wake, channel-context pause/proceed, DIG suspend/resume, and scan offload commands.
- WoW H2Cs consume `rtwdev->wow` state, including flags, pattern count, PNO config, security algorithms, key info, GTK/IGTK data, AKM, and wait state.
- Keep-alive, ARP response, EAPOL key response, and SA Query offload commands may first allocate firmware packet-offload IDs through `rtw89_fw_h2c_add_general_pkt()` and then embed the packet IDs in later H2Cs.
- `rtwdev->mac.ps_wait`, `rtwdev->wow.wait`, `rtwdev->mcc.wait`, and `rtwdev->mlo.wait` are used as synchronization objects for commands needing C2H acknowledgement.
- `rtwdev->refcount_ap_info` gates whether AP info H2C enable/disable is actually sent. In SER handling, a failed H2C is warned but treated as success to keep the refcount lifecycle coherent.
- `rtwdev->rfe_data` is mutated in place by RFE loading: firmware table arrays are populated and `rfe_data->rfe_parms` is updated to point at those arrays.
- `rtwdev->byr[band][bw]` is modified by the by-rate loader via `rtw89_phy_raw_byr_seek()` and byte extraction from each entry's packed 32-bit `data`.

## Dependencies

- Firmware command serialization depends heavily on H2C category/class/function constants, payload structs, bit masks, and setter helpers from `fw.h`.
- Hardware scan depends on channel-context helpers, scan cleanup/prehandle helpers, `rtw89_mac_scan_offload()`, chip-specific `mac_def->add_chan_list`, and `rtw89_mac_port_cfg_rx_sync()`.
- Scan mode behavior depends on entity mode, especially `RTW89_ENTITY_MODE_MCC`, and on firmware feature bits such as `SCAN_OFFLOAD_EXTRA_OP`.
- BE-generation scan offload depends on `rtwdev->chip->chip_gen == RTW89_CHIP_BE`, `rtwdev->mlo_dbcc_mode`, and BE scan fields in `struct rtw89_scan_option`.
- WoW command construction depends on `struct rtw89_wow_param`, cfg80211 scheduled-scan request data, offloaded packet builders, and mac80211 MLD checks.
- Waited H2Cs depend on C2H completion paths outside this chunk. Local searches show the matching wait conditions are completed from `mac.c` for MCC, MRC, and MLO reports/acks.
- RFE table loading depends on earlier firmware parsing that populates `rtwdev->rfe_data` and its `struct rtw89_txpwr_conf` descriptors. This chunk only consumes parsed table metadata and data pointers.
- Power-limit array dimensions and rate/regulatory constants come from core/chip headers, including band, bandwidth, rate section, NSS, OFDMA, beamforming, regulatory domain, RU, and 6 GHz power-mode enumerations.

## Risks And Invariants

- Several APIs assume non-null `rtwvif_link`; only `rtw89_hw_scan_offload()` explicitly rejects NULL. Other functions dereference it for `mac_id`, `mac_idx`, `link_id`, or VIF conversion.
- Scan start has a multi-step side-effect sequence after prehandle succeeds. A later failure path is not visible in this function because the remaining calls return void; correctness relies on scan completion/abort always restoring queues, filters, RX sync, DIG, and scan state.
- `rtw89_hw_scan_abort()` calls completion even if scan-offload stop returns an error, relying on scan abort firmware behavior described in the local comment.
- `rtw89_hw_scan_set_extra_op_info()` accepts the first other active VIF link and ignores the `scan_op` parameter. The extra operating-channel policy is therefore tied to active-list order and external list invariants.
- `rtw89_fw_h2c_keep_alive()` maps any packet-offload add failure to `-EPERM`, while similar functions propagate the underlying error. Callers cannot distinguish allocation, unsupported packet type, or firmware command failures from this function alone.
- `rtw89_fw_h2c_cfg_pno()` copies `nd_config->n_match_sets` entries into fixed H2C arrays without visible chunk-local bounds checks. It relies on earlier WoW/PNO setup to validate match-set count and SSID lengths.
- `rtw89_fw_h2c_wow_gtk_ofld()` allocates the skb before adding dependent general packets. If general-packet setup fails, it frees the skb but any earlier successfully added packet offloads are not rolled back here.
- `rtw89_h2c_tx_and_wait()` uses `lockdep_assert_wiphy()`, so waited H2Cs must be called with the wiphy lock held.
- MRC add builds a variable-length payload by summing `struct_size()` values for each slot and then doing `void *` pointer arithmetic over appended flexible structures. Correctness depends on `slot_num` and each `role_num` already being within firmware/header maximums.
- RFE entry validation skips invalid entries silently. That protects array bounds but can mask malformed firmware tables unless higher-level parsing or debug output reports dropped entries.
- `__fw_txpwr_entry_acceptable()` supports firmware entries larger than the compiled struct only when the extension bytes are zero, but accepts compiled structs larger than `ent_sz` because the copy helper zero-initializes the local entry before partial copy.
- `rtw89_fw_has_da_txpwr_table()` only marks `has_da` true if every chip-supported band has both DA limit and DA RU limit tables.

## Unresolved Cross-Chunk References

- Lines before 9121 define the earlier hardware scan helpers used here, including scan list construction, prehandle/cleanup, beacon/NoA update internals, scan packet handling, and `rtw89_hw_scan_update_link_beacon_noa()`.
- The C2H handlers that complete `rtw89_h2c_tx_and_wait()` conditions are outside this chunk, mainly in `mac.c`, so timeout behavior and payload validation are not visible here.
- `rtw89_mac_scan_offload()` and generation-specific scan H2C formatting are outside this range; this chunk only prepares `struct rtw89_scan_option`.
- Firmware packet-offload table management for `rtw89_fw_h2c_add_general_pkt()` is outside this chunk, so packet ID allocation lifetime and cleanup are unresolved here.
- WoW setup code that populates `rtwdev->wow` flags, pattern CAM data, security algorithms, GTK/IGTK material, PNO config, and `nd_config` bounds is outside this chunk.
- Channel orchestration in `chan.c` constructs the MCC/MRC argument structs consumed here; this chunk does not validate all enum ranges, group IDs, schedule IDs, slot counts, or role counts.
- Earlier firmware parsing code populates `rtwdev->rfe_data` and `struct rtw89_txpwr_conf` fields. This chunk cannot prove the backing memory lifetime, `num_ents * ent_sz` overflow safety, or source section integrity.
- The consumer path for `rtw89_load_rfe_data_from_fw()` is outside this chunk, so the timing of RFE overlay relative to PHY/RF initialization is unresolved.
