# Chunk Research: chunk_bb576e92209a_0001

Source path: `sources/linux/drivers/net/wireless/ath/ath10k/wmi.c`
Line range: 1-7927

## Scope

This chunk is the opening and largest behavioral slice of the non-TLV ath10k WMI implementation. It covers WMI command/parameter maps for multiple firmware ABI families, core WMI skb allocation and HTC transport glue, management frame TX/RX handling, scan and survey events, firmware stats parsing, beacon/SWBA processing, DFS and spectral phy-error handling, service-ready/ready processing, event dispatch for main/10.x/10.2/10.4 WMI event IDs, WMI service connection, and command-buffer generators through the start of the pdev WMM generator.

The requested range ends at line 7927 inside the declaration of `ath10k_wmi_op_gen_pdev_set_wmm()`. The body of that function, the remaining command generators, the `struct wmi_ops` tables, and final WMI attach/selection logic are outside this chunk.

## APIs And Data Defined

Major static data maps:

- `wmi_cmd_map`, `wmi_10x_cmd_map`, `wmi_10_2_4_cmd_map`, `wmi_10_4_cmd_map`, and `wmi_10_2_cmd_map` map abstract ath10k WMI operation names to firmware-specific command IDs. Unsupported firmware features are explicitly represented with `WMI_CMD_UNSUPPORTED`.
- `wmi_peer_param_map`, `wmi_vdev_param_map`, `wmi_10x_vdev_param_map`, `wmi_10_2_4_vdev_param_map`, `wmi_10_4_vdev_param_map`, `wmi_pdev_param_map`, `wmi_10x_pdev_param_map`, `wmi_10_2_4_pdev_param_map`, and `wmi_10_4_pdev_param_map` translate generic pdev/vdev/peer parameter names to ABI-specific numeric IDs.
- `wmi_key_cipher_suites` and `wmi_tlv_key_cipher_suites` translate ath10k cipher enum values to non-TLV and TLV WMI cipher encodings.
- `wmi_peer_flags_map`, `wmi_10x_peer_flags_map`, and `wmi_10_2_peer_flags_map` encode peer association flags for different firmware lines.

Exported or externally referenced functions visible in this chunk include:

- Channel and scan helpers: `ath10k_wmi_put_wmi_channel()`, `ath10k_wmi_start_scan_verify()`, `ath10k_wmi_put_start_scan_common()`, `ath10k_wmi_start_scan_init()`.
- WMI readiness/transport helpers: `ath10k_wmi_wait_for_service_ready()`, `ath10k_wmi_wait_for_unified_ready()`, `ath10k_wmi_alloc_skb()`, `ath10k_wmi_cmd_send_nowait()`, `ath10k_wmi_cmd_send()`, `ath10k_wmi_connect()`.
- Event handlers: `ath10k_wmi_event_scan()`, `ath10k_wmi_event_mgmt_tx_compl()`, `ath10k_wmi_event_mgmt_tx_bundle_compl()`, `ath10k_wmi_event_mgmt_rx()`, `ath10k_wmi_event_chan_info()`, `ath10k_wmi_event_echo()`, `ath10k_wmi_event_debug_mesg()`, `ath10k_wmi_event_update_stats()`, `ath10k_wmi_event_vdev_start_resp()`, `ath10k_wmi_event_vdev_stopped()`, `ath10k_wmi_event_peer_sta_kickout()`, `ath10k_wmi_event_host_swba()`, `ath10k_wmi_event_dfs()`, `ath10k_wmi_event_spectral_scan()`, `ath10k_wmi_event_phyerr()`, `ath10k_wmi_event_roam()`, `ath10k_wmi_event_wow_wakeup_host()`, `ath10k_wmi_event_pdev_tpc_config()`, `ath10k_wmi_event_tpc_final_table()`, `ath10k_wmi_event_ready()`, and `ath10k_wmi_event_service_available()`.
- Stats/TPC helpers: `ath10k_wmi_pull_pdev_stats_base()`, `ath10k_wmi_pull_pdev_stats_tx()`, `ath10k_wmi_pull_pdev_stats_rx()`, `ath10k_wmi_pull_pdev_stats_extra()`, `ath10k_wmi_pull_peer_stats()`, `ath10k_wmi_tpc_config_get_rate_code()`.
- Phyerr parser API: `ath10k_wmi_op_pull_phyerr_ev()` plus 10.4-specific static variants.
- WMM helper: `ath10k_wmi_set_wmm_param()`.

Private generator functions in this chunk allocate and fill firmware command payloads for pdev base MAC/regdomain/suspend/resume/set-param/init, management TX, start/stop scan, vdev create/delete/start/stop/up/down/set-param/install-key/spectral config, peer create/delete/flush/set-param/assoc, GPIO, STA/AP powersave, scan channel list, pdev temperature and BSS channel-info requests, and beacon DMA references.

Many static `pull_*` parser functions populate neutral argument structs from ABI-specific wire layouts. These are later selected through `struct wmi_ops` tables outside this line range.

## Control Flow

The WMI send path is centered on `ath10k_wmi_cmd_send()`:

1. It rejects `WMI_CMD_UNSUPPORTED`, frees the skb, and returns `-EOPNOTSUPP`.
2. It waits on `ar->wmi.tx_credits_wq` while attempting to send pending beacons first.
3. It calls `ath10k_wmi_cmd_send_nowait()`, which pushes a `wmi_cmd_hdr`, fills the command ID, traces the command, and sends the skb over HTC endpoint `ar->wmi.eid`.
4. If the device is wedged or crash-flush is active, errors are normalized to shutdown. A persistent `-EAGAIN` timeout logs and starts core recovery.

The RX path is transport-driven:

1. `ath10k_wmi_connect()` registers HTC endpoint callbacks.
2. HTC RX calls `ath10k_wmi_process_rx()`, which delegates to the firmware-family-specific `ath10k_wmi_rx()` operation.
3. `ath10k_wmi_op_rx()`, `ath10k_wmi_10_1_op_rx()`, `ath10k_wmi_10_2_op_rx()`, and `ath10k_wmi_10_4_op_rx()` strip the WMI header, trace the event, optionally pass events through testmode, and switch on the firmware-specific event ID.
4. Most handlers consume the payload and return ownership to the dispatcher, which frees the skb. `ath10k_wmi_event_mgmt_rx()` takes skb ownership and submits it to mac80211. `ath10k_wmi_event_service_ready()` queues deferred work and takes ownership until the worker frees the skb.

Scan event control flow is a small state machine guarded by `ar->data_lock`. `STARTED` moves `ATH10K_SCAN_STARTING` to `ATH10K_SCAN_RUNNING` and completes scan-start waiters. `COMPLETED` finishes running or aborting scans. `BSS_CHANNEL` clears `ar->scan_channel`. `FOREIGN_CHANNEL` updates `ar->scan_channel` and completes remain-on-channel waiters when the ROC frequency matches. Invalid events for the current scan state are warned and otherwise ignored.

Management RX control flow parses the WMI header variant, validates/trims the MSDU length, translates channel/rate/RSSI metadata into `ieee80211_rx_status`, drops frames during CAC or with decrypt/key/CRC errors, marks MIC/decrypt status, handles WEP reauth and beacon side effects, then calls `ieee80211_rx_ni()`.

SWBA/beacon control flow processes a vdev bitmap from firmware, finds each active `ath10k_vif`, gets a fresh mac80211 beacon, updates sequence/TIM/NoA information, DMA maps or copies the beacon into a preallocated buffer, records it under `data_lock`, and finally sends scheduled beacons via WMI when credits allow.

DFS/phyerr control flow first parses a phyerr-event header, then iterates individual phyerr records. Radar records are fed to the DFS pattern detector; if host DFS confirmation is supported in FCC mode, a radar-found command is queued and confirmation work waits briefly for firmware status before reporting radar to mac80211. Spectral FFT TLVs are passed to the spectral subsystem.

Service-ready control flow is deferred to `ath10k_wmi_event_service_ready_work()` on `ar->workqueue_aux`. It parses firmware capabilities and service maps, updates hardware capability fields, handles peer-caching-derived resource counts, allocates requested coherent host-memory chunks unless equivalent chunks already exist, frees the service-ready skb, and completes `ar->wmi.service_ready`.

Command generator control flow is mostly linear: validate argument bounds or unsupported IDs, allocate a zeroed WMI skb with `ath10k_wmi_alloc_skb()`, fill little-endian firmware structs, copy MAC addresses/IE/key/rate arrays as needed, and return either the skb or an `ERR_PTR()`.

## State And Data Effects

This chunk mutates several central `struct ath10k` sub-states:

- `ar->wmi`: endpoint ID, service map, completions, barrier completion, memory chunk array, pending management-TX IDR, and service-ready skb pointer.
- `ar->scan`: scan state, started/on-channel completions, ROC state, and `ar->scan_channel`.
- Firmware/hardware capability fields: TX power bounds, HT/VHT caps, supported MCS, firmware version fields, PHY capability, RF chain count, EEPROM/regulatory channel ranges, system capability, chain masks, max peer/vdev counts under peer caching, and wiphy firmware-version string.
- Survey state: `ar->survey[]`, `ar->survey_last_cycle_count`, `ar->survey_last_rx_clear_count`, and `ar->ch_info_can_report_survey`.
- Beacon state per `ath10k_vif`: `beacon`, `beacon_state`, `beacon_buf`, DMA address storage, and mac80211 CSA countdown effects.
- DFS state: DFS counters, `ar->last_radar_info`, `ar->radar_conf_state`, `ar->wmi.radar_confirm`, and mac80211 radar notification.
- Completion state: `ar->vdev_setup_done`, `ar->bss_survey_done`, `ar->wow.wakeup_completed`, `ar->wmi.unified_ready`, and scan completions.
- Debug/thermal/statistics side effects through `ath10k_debug_fw_stats_process()`, `ath10k_debug_tpc_stats_process()`, `ath10k_debug_tpc_stats_final_process()`, and `ath10k_thermal_event_temperature()`.

The event parsers advance skb data with `skb_pull()` and often trim payloads with `skb_trim()`. Most wire fields are converted with `__le32_to_cpu()`/`__cpu_to_le32()`, and many generated command buffers contain packed firmware ABI structs.

Locking is mixed: scan, peer, survey, beacon, and radar-confirmation shared state use `spin_lock_bh(&ar->data_lock)`. WMI waits use completions and wait queues. Service-ready memory allocation runs in worker context because it can sleep and uses `GFP_KERNEL`.

## Dependencies

Local headers provide most type and contract definitions: `core.h`, `htc.h`, `debug.h`, `wmi.h`, `wmi-tlv.h`, `mac.h`, `testmode.h`, `wmi-ops.h`, `p2p.h`, `hw.h`, `hif.h`, and `txrx.h`.

Kernel and mac80211 dependencies include skbuff manipulation, DMA mapping/coherent allocation, IDR lookup/removal, completions, wait queues, workqueues, spinlocks, `ieee80211_*` RX/TX/beacon/TDLS/CSA/ROC APIs, channel/frequency helpers, survey reporting, regulatory DFS notification, and cfg80211 band/channel definitions.

ath10k subsystem dependencies include:

- HTC transport: `ath10k_htc_alloc_skb()`, `ath10k_htc_send()`, and `ath10k_htc_connect_service()`.
- HIF/core recovery: `ath10k_hif_send_complete_check()` and `ath10k_core_start_recovery()`.
- mac/peer helpers: `ath10k_scan_state_str()`, `__ath10k_scan_finish()`, `ath10k_mac_is_peer_wep_key_set()`, `ath10k_mac_bitrate_to_idx()`, `ath10k_mac_handle_beacon()`, `ath10k_mac_handle_beacon_miss()`, `ath10k_peer_find()`, `ath10k_peer_find_by_id()`, `ath10k_get_arvif()`, `ath10k_mac_vif_beacon_free()`, and `ath10k_tx_h_seq_no()`.
- WMI abstraction wrappers and macros from later/other files: `ath10k_wmi_rx()`, `ath10k_wmi_pull_scan()`, `ath10k_wmi_pull_mgmt_rx()`, `ath10k_wmi_pull_ch_info()`, `ath10k_wmi_pull_swba()`, `ath10k_wmi_pull_svc_rdy()`, `ath10k_wmi_pull_rdy()`, `ath10k_wmi_report_radar_found()`, and the public send wrappers that consume generator functions.
- Debug/testmode/spectral/thermal paths: tracepoints, `ath10k_tm_event_wmi()`, `ath10k_spectral_process_fft()`, `ath10k_debug_fw_stats_process()`, and thermal event reporting.

The generated command and event structs, enum constants, bitfield helpers such as `SM()`/`MS()`, target resource constants, WMI service bits, and firmware feature bits are declared outside this chunk, mostly in the included ath10k headers.

## Risks And Invariants

- ABI mapping tables are high-risk data. A wrong command ID or parameter ID can send a well-formed command with the wrong firmware meaning. Unsupported entries must remain explicit so callers can return `-EOPNOTSUPP` instead of sending invalid IDs.
- WMI skb allocation assumes 4-byte alignment and zero padding. Callers rely on `ath10k_wmi_alloc_skb()` to round lengths, reserve WMI headroom, and clear tail padding before firmware sees the buffer.
- `ath10k_wmi_cmd_send_nowait()` pushes a header and pulls it back only on send failure. Ownership transfer to HTC on success is an important invariant.
- `ath10k_wmi_cmd_send()` executes the send attempt inside a wait-queue condition expression. Side effects there are intentional; changing it like a pure predicate can break credit handling and recovery behavior.
- Management TX completion must remove the IDR entry and DMA-unmap the original skb exactly once. Invalid descriptor completions are warned and still attempt `idr_remove()`.
- In `ath10k_wmi_event_mgmt_tx_bundle_compl()`, `param.status` is populated from `arg.desc_ids[i]` in the visible code rather than a status array. That may be intentional if the firmware encodes status differently, but it is suspicious and needs cross-checking with the bundle event struct definition.
- Management RX parsing trusts the presence of extension info after an aligned MSDU when `WMI_RX_STATUS_EXT_INFO` is set; it checks only the MSDU length before copying `struct wmi_mgmt_rx_ext_info`. The enclosing firmware ABI must guarantee enough bytes for ext info.
- `ath10k_wmi_event_debug_print()` reads `skb->data[i - 1]` after the loop. If a zero-length skb reached this handler, `i` would be zero and the read would underflow. Dispatchers presumably only route valid firmware debug-print payloads, but the chunk itself does not guard the empty case.
- `freq_to_idx()` returns the running index even when no matching channel is found. Callers only reject indices beyond `ARRAY_SIZE(ar->survey)`, so a non-matching frequency can alias a valid trailing survey slot if the wiphy channel count is less than the fixed survey array size.
- Service-ready memory allocation assumes `ar->wmi.num_mem_chunks` can index `ar->wmi.mem_chunks` for each firmware request. The worker checks `num_mem_reqs > WMI_MAX_MEM_REQS`, but `ath10k_wmi_alloc_chunk()` itself does not independently bounds-check `idx`.
- Host-memory reuse compares one chunk per request ID and exact computed size. Multi-chunk allocation is structurally supported by `ath10k_wmi_alloc_host_mem()`, but `ath10k_wmi_alloc_chunk()` currently returns `num_units` on success, so each request is allocated as one chunk unless DMA allocation fails outright.
- DFS confirmation state depends on serialized updates under `data_lock` and completion timing. Missing firmware confirmation is deliberately treated as real radar.
- SWBA beacon ownership is subtle: old beacons can be freed/replaced under `data_lock`, new beacons can be dropped on overrun, and DMA mapping differs depending on whether a preallocated beacon buffer exists.
- Several stats parsers allocate per-record stats with `GFP_ATOMIC` and silently skip records on allocation failure while still advancing the skb. This preserves parser alignment but produces partial stats.
- Many parser functions mutate `skb->data` with `skb_pull()`. Reusing the same skb after a failed parse can observe an advanced cursor.
- The chunk boundary leaves `ath10k_wmi_op_gen_pdev_set_wmm()` incomplete. Any analysis of WMM command generation must continue after line 7927.

## Unresolved Cross-Chunk References

- The `struct wmi_ops` instances that bind the parser/generator functions in this chunk to firmware families are after line 7927. The `rg` references show these functions are assigned later, but the declarations are not part of this chunk.
- `ath10k_wmi_op_gen_pdev_set_wmm()` starts at lines 7925-7927 and continues outside the requested range, along with remaining command generators such as request-stats, force-fw-hang, dbglog, pktlog, quiet mode, ADDBA/DELBA, TDLS, radar-found, and other 10.2.4/10.4-specific commands.
- WMI attach/initialization logic that selects `ar->wmi.cmd`, `ar->wmi.vdev_param`, `ar->wmi.pdev_param`, `ar->wmi.peer_flags`, and `ar->wmi.ops` is outside this chunk.
- Public wrapper functions declared in `wmi-ops.h` and used elsewhere, such as `ath10k_wmi_beacon_send_ref_nowait()` and `ath10k_wmi_report_radar_found()`, are not defined in this visible range.
- TLV WMI support is referenced through headers and cipher maps, but TLV-specific event/command implementations are outside this non-TLV chunk or later in the file.
- The exact layouts for all WMI wire structs and service/feature constants are in included headers, not in this chunk. Full ABI validation requires cross-referencing `wmi.h`, `wmi-tlv.h`, `wmi-ops.h`, and hardware target parameter definitions.
- The source file continues to line 9640, so the final file-level behavior includes additional generators and final setup not summarized here by design.
