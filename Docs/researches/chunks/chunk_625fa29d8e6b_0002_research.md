# Chunk Research: chunk_625fa29d8e6b_0002

Source path: `sources/linux/drivers/net/wireless/ath/ath10k/wmi.c`
Line range: 7928-9640

## Scope

This chunk is the final visible slice of `ath10k` WMI implementation logic in this file. It starts inside `ath10k_wmi_op_gen_pdev_set_wmm()` and ends at the close of `ath10k_wmi_detach()`. The range covers WMI command-buffer builders, firmware statistics text formatting helpers, firmware-version-specific `struct wmi_ops` dispatch tables, WMI attach selection, host-memory cleanup, and management-TX pending-IDR cleanup.

The main role of this chunk is to bridge generic helper implementations into the runtime operation table selected by `ath10k_wmi_attach()` according to `ar->running_fw->fw_file.wmi_op_version`.

## APIs And Entry Points

- `ath10k_wmi_op_gen_pdev_set_wmm()` builds `WMI_PDEV_SET_WMM_PARAMS` payloads from `struct wmi_wmm_params_all_arg`; it relies on `ath10k_wmi_set_wmm_param()` defined immediately before this chunk.
- Generic command builders in this chunk allocate an skb via `ath10k_wmi_alloc_skb()`, populate little-endian firmware command structs, log with `ath10k_dbg()`, and return either `struct sk_buff *` or `ERR_PTR(-ENOMEM/-EINVAL)`.
- Command builders include request-stats, force-firmware-hang, dbglog configuration, packet-log enable/disable, quiet mode, ADDBA/DELBA control, TPC config/table request, adaptive CCA, 10.4 extended resource config, TDLS state/update, radar-found reporting, per-peer-per-TID config, echo, and 10.2.4 BB timing.
- `ath10k_wmi_main_op_fw_stats_fill()`, `ath10k_wmi_10x_op_fw_stats_fill()`, and `ath10k_wmi_10_4_op_fw_stats_fill()` are exported formatter callbacks used through `wmi_ops.fw_stats_fill`.
- `ath10k_wmi_op_get_vdev_subtype()`, `ath10k_wmi_10_2_4_op_get_vdev_subtype()`, and `ath10k_wmi_10_4_op_get_vdev_subtype()` translate common `enum wmi_vdev_subtype` values into firmware-family-specific constants.
- `ath10k_wmi_barrier()` is an exported synchronization helper. It reinitializes `ar->wmi.barrier`, sends a WMI echo with `ATH10K_WMI_BARRIER_ECHO_ID`, and waits for the echo event path to complete the barrier.
- `ath10k_wmi_attach()` is the visible attach entry point. It selects WMI operation tables, command maps, parameter maps, peer flags, and key cipher suites for main, 10.1, 10.2, 10.2.4, 10.4, and TLV firmware operation versions.
- `ath10k_wmi_free_host_mem()` frees firmware-requested coherent DMA memory chunks stored in `ar->wmi.mem_chunks`.
- `ath10k_wmi_detach()` cleans pending management TX references when the firmware uses `ATH10K_FW_FEATURE_MGMT_TX_BY_REF`, cancels service-ready work, and frees `ar->svc_rdy_skb`.

## Control Flow

Most command-generation helpers follow the same straight-line pattern:

1. Validate mandatory pointer arguments when needed, such as `mac` in ADDBA/DELBA builders.
2. Allocate an skb sized to the exact firmware command struct, or to a computed variable length for TDLS peer channel lists.
3. Cast `skb->data` to the firmware command struct and write fields with `__cpu_to_le32()`, `__cpu_to_le64()`, or `cpu_to_le32()`.
4. Copy MAC addresses or channel descriptors where needed.
5. Emit a WMI debug trace and return the skb to the wrapper send path.

Stats formatting has a different flow. It takes an already-populated `struct ath10k_fw_stats`, locks `ar->data_lock`, locates the first pdev stats entry, counts vdev and peer lists, appends formatted sections into a fixed-size `ATH10K_FW_STATS_BUF_SIZE` buffer with `scnprintf()`, unlocks, and then explicitly NUL-terminates the output. The main branch formats base/TX/RX pdev stats; 10.x adds extra pdev stats; 10.4 adds extended pdev TX/RX fields, extended vdev FTM counters, and optional extended peer duration records.

The `wmi_ops` tables at lines 9148-9515 are dispatch-data control flow. Higher-level code calls wrappers from `wmi-ops.h`, and those wrappers call function pointers selected here. Main, 10.1, 10.2, 10.2.4, and 10.4 share many generic command/event helpers but override firmware-version-specific RX dispatchers, stats pullers, init builders, peer association builders, service maps, SWBA parsers, management RX parsers, 10.4 TDLS/resource/radar helpers, and subtype mapping.

`ath10k_wmi_attach()` performs a switch on `wmi_op_version`. For all non-TLV families it assigns the relevant `wmi_ops`, command map, vdev/pdev/peer maps, peer flags map, and cipher-suite table. The TLV case delegates table setup to `ath10k_wmi_tlv_attach()` and only sets `wmi_tlv_key_cipher_suites`. Unsupported or unset versions log an error and return `-EINVAL`. After successful selection it initializes four completions, initializes two work items, and conditionally initializes the `mgmt_pending_tx` IDR.

`ath10k_wmi_barrier()` relies on cross-chunk event handling: it sends the echo command, then waits for the echo event parser to see `ATH10K_WMI_BARRIER_ECHO_ID` and call `complete(&ar->wmi.barrier)`.

## State And Data Effects

- Command builders mutate only newly allocated skb payload memory and leave global driver state unchanged, except for reading state such as `ar->wmi.svc_map`, `ar->coex_gpio_pin`, and firmware feature bits.
- All firmware-visible integer command fields are converted to little endian. 10.4 dbglog configuration uses 64-bit module bitmaps, while older/main dbglog configuration truncates/stores module bitmaps in 32-bit fields despite accepting `u64 module_enable`.
- `ath10k_wmi_op_gen_dbglog_cfg()` and `ath10k_wmi_10_4_op_gen_dbglog_cfg()` treat `module_enable == 0` as reset-to-default behavior: WARN level and all modules valid/enabled.
- `ath10k_wmi_op_gen_pktlog_enable()` masks caller input with `ATH10K_PKTLOG_ANY` before sending it to firmware.
- `ath10k_wmi_10_4_ext_resource_config()` derives `max_tdls_concurrent_sleep_sta` from `WMI_SERVICE_TDLS_UAPSD_SLEEP_STA` in `ar->wmi.svc_map`, sets coex GPIO fields, and populates TDLS resource limits.
- `ath10k_wmi_10_4_gen_update_fw_tdls_state()` may downgrade active TDLS enable to passive when `WMI_SERVICE_TDLS_EXPLICIT_MODE_ONLY` is set, and enables TDLS buffer-station options based on `WMI_SERVICE_TDLS_UAPSD_BUFFER_STA`.
- `ath10k_wmi_10_4_gen_tdls_peer_update()` computes a variable payload length from `cap->peer_chan_len`, encodes peer QoS with `ath10k_wmi_prepare_peer_qos()`, copies supported operating classes, and serializes each channel with `ath10k_wmi_put_wmi_channel()`.
- Stats formatting reads shared stats lists under `ar->data_lock`. It writes into caller-provided `buf`, updates only local `len`, and does not free or re-link stats entries.
- `ath10k_wmi_attach()` mutates `ar->wmi.*` function-table/map pointers, `ar->wmi_key_cipher`, completions, work structs, and conditionally `ar->wmi.mgmt_pending_tx`.
- `ath10k_wmi_free_host_mem()` calls `dma_free_coherent()` for every chunk in `ar->wmi.mem_chunks` and resets `ar->wmi.num_mem_chunks` to zero.
- `ath10k_wmi_detach()` walks `ar->wmi.mgmt_pending_tx` under `ar->data_lock`, unmaps DMA for each stored management frame, frees the skb with `ieee80211_free_txskb()`, frees the wrapper allocation, destroys the IDR, cancels service-ready work, and frees `ar->svc_rdy_skb`.

## Dependencies

- Local WMI allocation/send infrastructure: `ath10k_wmi_alloc_skb()`, `ath10k_wmi_echo()`, `ath10k_wmi_put_wmi_channel()`, and the wrapper function-pointer layer in `wmi-ops.h`.
- Firmware ABI structs and constants from `wmi.h`: command structs, stats structs, service IDs, vdev subtype constants, TDLS flags, dbglog bitfield masks, packet-log masks, barrier timeout, WMI operation-version enums, command maps, parameter maps, and peer flag maps.
- Linux kernel facilities: `struct sk_buff`, `ERR_PTR()`, endian conversion helpers, `scnprintf()`, list traversal/counting helpers, completions, workqueues, IDR, spinlocks, DMA coherent/single mapping APIs, and `ieee80211_free_txskb()`.
- `ar->data_lock` protects stats traversal and management-TX pending cleanup in this chunk.
- Cross-file lifecycle callers include core attach/detach paths in `core.c`, which call `ath10k_wmi_attach()`, `ath10k_wmi_detach()`, `ath10k_wmi_free_host_mem()`, and `ath10k_wmi_barrier()`.
- TLV support is intentionally external: `ath10k_wmi_tlv_attach()` and TLV-specific management-TX cleanup interactions live outside this chunk.

## Risks And Invariants

- Every generated command skb must match the exact firmware ABI size and field order. A wrong struct, missing endian conversion, or incorrect variable-length TDLS channel calculation would be firmware-visible corruption.
- Null MAC pointers are rejected in ADDBA/DELBA builders, but many other pointer arguments are trusted. Callers must provide valid `arg`, `cap`, and channel arrays, especially for `ath10k_wmi_10_4_gen_tdls_peer_update()` where `cap->peer_chan_len` controls both allocation size and the loop over `chan_arg`.
- The stats formatters assume `ATH10K_FW_STATS_BUF_SIZE` bounds are respected by `scnprintf()`, but `len` can grow beyond `buf_len`; the final termination branch uses `buf[len - 1]` when `len >= buf_len`, which is safe only if `scnprintf()` semantics keep `len` from overflowing pathological values. This relies on ordinary bounded formatting behavior and sane stats list lengths.
- Stats lists must remain stable while `ar->data_lock` is held. Any future producer that mutates `fw_stats` without the same lock would race the formatter.
- `ath10k_wmi_10_4_op_fw_stats_fill()` casts vdev list entries to `struct ath10k_fw_stats_vdev_extd`; that is valid only for 10.4 stats pullers that populated the list with the extended layout.
- Operation-table omissions are meaningful. Several callbacks are intentionally not implemented for some firmware families; wrappers/callers must tolerate absent function pointers or gate feature use by firmware family/service bits.
- `ath10k_wmi_attach()` must keep the selected ops table consistent with command and parameter maps. Mixing a 10.4 ops table with a 10.2 command map, for example, would send incorrect command IDs and parameter IDs.
- Management-TX cleanup assumes `mgmt_pending_tx` is initialized exactly when `ATH10K_FW_FEATURE_MGMT_TX_BY_REF` is set, and that entries contain `struct ath10k_mgmt_tx_pkt_addr` with a live skb and DMA mapping.
- `ath10k_wmi_detach()` cancels `svc_rdy_work` after IDR cleanup; service-ready work and management-TX completion paths must not concurrently add new pending IDR entries during detach.
- `ath10k_wmi_barrier()` depends on echo command support in the selected ops table and on event RX still running. It returns `-ETIMEDOUT` if the echo event is lost or RX is stopped.

## Unresolved Cross-Chunk References

- The chunk begins after the start of `ath10k_wmi_op_gen_pdev_set_wmm()` and after the definition of `ath10k_wmi_set_wmm_param()`, so the function signature and helper definition are only partially visible here.
- Most functions installed into `wmi_ops` tables are defined in earlier chunks: RX dispatchers, event pullers, init builders, scan/vdev/peer command builders, GPIO builders, management TX builder, service-ready work, and firmware stats pullers.
- `ATH10K_WMI_BARRIER_ECHO_ID` is defined near the top of the file, and echo event completion occurs earlier in `ath10k_wmi_event_echo()`.
- Command/parameter maps selected by `ath10k_wmi_attach()` are defined earlier in this file; their consistency with the ops tables cannot be fully verified from this chunk alone.
- `ath10k_wmi_tlv_attach()` and TLV-specific command generation live in `wmi-tlv.c`; this chunk only delegates the TLV attach case.
- The surrounding firmware stats parsing functions that populate `struct ath10k_fw_stats` lists appear earlier in this file. This chunk only formats already-parsed stats.
- The requested range ends at the end of `ath10k_wmi_detach()` and appears to be the end of this source file, but file-level includes, macros, and exported declarations are outside the range.
