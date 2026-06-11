# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi.c/chunk-0d01005b039b-00001-of-00002_research.md` |
| 2 | 262144-322313 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi.c/chunk-0d01005b039b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0d01005b039b-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi.c`

Partial view of ath10k’s WMI implementation: this file translates between mac80211/ath10k driver state and firmware WMI command/event ABIs for multiple firmware families: main, 10.x, 10.2, 10.2.4, and 10.4.

Purpose:
- Defines firmware-specific command ID maps, vdev/pdev/peer parameter maps, cipher maps, and peer flag maps.
- Allocates and sends WMI SKBs over HTC, including command headers and tx-credit handling.
- Parses many WMI events: service ready, ready, scan, management RX/TX completion, channel info, stats, SWBA/beacon, DFS/phyerr/spectral, roam, temperature, BSS channel survey, TDLS, peer power-save state, WoW, TPC.
- Generates command payloads for init, scan start/stop, vdev lifecycle, peer lifecycle/association, keys, spectral config, GPIO, power-save, regdomain, pdev/vdev params, beacon DMA, and host memory chunks.

Important symbols/configuration:
- `wmi_cmd_map`, `wmi_10x_cmd_map`, `wmi_10_2_cmd_map`, `wmi_10_2_4_cmd_map`, `wmi_10_4_cmd_map`: firmware-version-specific command ID translation tables. Unsupported features are explicit via `WMI_CMD_UNSUPPORTED`.
- `wmi_vdev_param_map`, `wmi_10x_vdev_param_map`, `wmi_10_2_4_vdev_param_map`, `wmi_10_4_vdev_param_map`: maps logical vdev parameters to firmware IDs.
- `wmi_pdev_param_map`, `wmi_10x_pdev_param_map`, `wmi_10_2_4_pdev_param_map`, `wmi_10_4_pdev_param_map`: same for pdev parameters.
- `wmi_key_cipher_suites`, `wmi_tlv_key_cipher_suites`: cipher enum remapping between generic WMI and TLV WMI.
- `ATH10K_WMI_BARRIER_ECHO_ID`, `ATH10K_WMI_BARRIER_TIMEOUT_HZ`, `ATH10K_WMI_DFS_CONF_TIMEOUT_HZ`: synchronization and DFS confirmation constants.
- `ath10k_wmi_alloc_skb()`: central allocator; rounds payload length to 4 bytes, reserves WMI headroom, zeroes payload.
- `ath10k_wmi_cmd_send_nowait()` and `ath10k_wmi_cmd_send()`: command transmission path. The blocking variant waits on tx credits, prioritizes pending beacons, detects wedged/crash-flush state, and triggers recovery on timeout.
- `ath10k_wmi_op_rx()`, `ath10k_wmi_10_1_op_rx()`, `ath10k_wmi_10_2_op_rx()`, `ath10k_wmi_10_4_op_rx()`: firmware-specific event dispatchers.

Dependencies:
- Linux networking/mac80211 primitives: `sk_buff`, `ieee80211_*`, `cfg80211_find_ie`, `survey_info`, RX/TX status flags, DFS/radar APIs.
- ath10k subsystems: `core`, `htc`, `debug`, `wmi`, `wmi-tlv`, `mac`, `testmode`, `wmi-ops`, `p2p`, `hw`, `hif`, `txrx`.
- Firmware ABI structs and constants from ath10k WMI headers are heavily embedded in casts and payload layout assumptions.
- DMA APIs are used for management TX completion and beacon buffers.
- Synchronization relies on completions, workqueues, spinlocks, wait queues, RCU, IDR, and firmware service bitmaps.

Integration role:
- This is the main WMI bridge between host driver and ath10k firmware. Higher-level mac80211 operations eventually become generated WMI command SKBs; firmware events return through HTC into the event dispatchers here.
- Service-ready processing configures firmware capabilities, service bitmaps, RF chains, channel ranges, firmware version, target memory requirements, peer-cache sizing, and host memory chunks before init.
- Scan events update ath10k scan state and complete scan/ROC completions.
- SWBA events drive beacon generation, TIM/NOA patching, DMA mapping/copying, and prioritized beacon submission.
- Management RX/TX handling connects firmware management frame paths to mac80211 RX/TX status.
- DFS and spectral handlers parse phyerr TLVs and feed either radar detection or spectral processing.

Risks and sharp edges:
- Many event parsers cast `skb->data` to firmware structs. Most check minimum length first, but correctness depends on exact ABI layout and version-specific dispatcher selection.
- Several loops intentionally skip unexposed firmware stats while still consuming bytes. Removing those “unused” pulls would desynchronize parsing of following structures.
- Beacon/SWBA handling is concurrency-sensitive: state transitions use `ar->data_lock`, DMA mappings must match freeing paths, and skipped/overrun beacons are possible.
- `ath10k_wmi_event_mgmt_tx_bundle_compl()` sets `param.status = __le32_to_cpu(arg.desc_ids[i])`; from the visible code this looks suspicious because status is derived from descriptor IDs rather than a status array.
- `ath10k_wmi_event_debug_print()` reads `skb->data[i - 1]` after the loop; if `skb->len == 0`, `i` remains 0 and this would index before the buffer.
- Host memory allocation multiplies `num_units * round_up(unit_len, 4)` without visible overflow guarding in this chunk.
- `freq_to_idx()` returns the running index even when no channel matches; callers only bounds-check against `ARRAY_SIZE(ar->survey)`, so unmatched but in-range indices could target the wrong survey slot.
- DFS behavior depends on build config `CONFIG_ATH10K_DFS_CERTIFIED`, firmware service bits, region, and timeout fallback. Missing firmware confirmation is treated as radar.

Study notes:
- Read the maps first; they explain why most command generators can be generic while command IDs/params vary by firmware branch.
- Track ownership of SKBs carefully: management RX consumes the skb via mac80211; service-ready queues work and frees later; most dispatcher paths free at `out`.
- Endianness conversion is pervasive. Host-facing fields are usually converted with `__le32_to_cpu`; command payloads use `__cpu_to_le32`.
- The file uses “pull” helpers as ABI parsers and “gen” helpers as ABI serializers. That distinction is useful when tracing a feature end to end.
- Firmware feature bits and service bits gate behavior such as extended management RX, single channel-info events, peer stats, BSS channel info, peer caching, DFS host confirmation, and ACK RSSI.

### Chunk 2: `chunk-0d01005b039b-00002-of-00002`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi.c`

Partial view of ath10k WMI command generation, firmware stats formatting, WMI operation-table selection, and attach/detach lifecycle.

Purpose:
This chunk implements helpers that allocate and populate WMI command `sk_buff`s for firmware control paths, plus firmware statistics text formatting and per-firmware-version `struct wmi_ops` dispatch tables. It is a key ABI boundary between ath10k host driver code and firmware-specific WMI command/event layouts.

Important symbols/configuration:
- Command generators:
  - `ath10k_wmi_op_gen_pdev_set_wmm`
  - `ath10k_wmi_op_gen_request_stats`
  - `ath10k_wmi_op_gen_force_fw_hang`
  - `ath10k_wmi_op_gen_dbglog_cfg`
  - `ath10k_wmi_10_4_op_gen_dbglog_cfg`
  - `ath10k_wmi_op_gen_pktlog_enable`
  - `ath10k_wmi_op_gen_pktlog_disable`
  - `ath10k_wmi_op_gen_pdev_set_quiet_mode`
  - ADDBA/DELBA helpers
  - 10.2.4 / 10.4-specific TPC, TDLS, radar, per-peer-per-TID, BB timing helpers.
- Stats formatting:
  - `ath10k_wmi_main_op_fw_stats_fill`
  - `ath10k_wmi_10x_op_fw_stats_fill`
  - `ath10k_wmi_10_4_op_fw_stats_fill`
  - Shared fill helpers for PDEV, VDEV, peer, and extended peer stats.
- Version dispatch:
  - `wmi_ops`
  - `wmi_10_1_ops`
  - `wmi_10_2_ops`
  - `wmi_10_2_4_ops`
  - `wmi_10_4_ops`
- Attach/detach:
  - `ath10k_wmi_attach`
  - `ath10k_wmi_detach`
  - `ath10k_wmi_free_host_mem`
  - `ath10k_wmi_barrier`

Dependencies:
- Kernel networking/buffer primitives: `struct sk_buff`, `skb->data`, `dev_kfree_skb`, `ieee80211_free_txskb`.
- Kernel endian/bit helpers: `__cpu_to_le32`, `__cpu_to_le64`, `cpu_to_le32`, `__le32_to_cpu`, `SM`, `MS`, `test_bit`.
- Kernel list/locking/completion APIs: `list_for_each_entry`, `list_first_entry_or_null`, `list_count_nodes`, `spin_lock_bh`, `wait_for_completion_timeout`, `init_completion`.
- DMA/id allocator APIs for management TX cleanup: `dma_free_coherent`, `dma_unmap_single`, `idr_for_each`, `idr_destroy`.
- ath10k-local ABI structs/constants such as `wmi_*_cmd`, `ath10k_fw_stats_*`, WMI service bits, command maps, parameter maps, peer flag maps, and firmware feature flags.

Integration role:
`ath10k_wmi_attach()` selects the correct WMI command map, parameter maps, cipher suite table, peer flag map, and `wmi_ops` table based on `ar->running_fw->fw_file.wmi_op_version`. Higher-level driver code can then call abstract WMI operations while this file routes to main, 10.1, 10.2, 10.2.4, 10.4, or TLV-specific implementations. The generated `sk_buff`s are firmware ABI payloads, so structure sizes, field ordering, and endian conversion are central.

Risks:
- ABI/layout risk: command generators cast `skb->data` directly to firmware command structs; any mismatch with firmware expectations breaks command interpretation.
- Endianness risk: almost all scalar firmware fields are little-endian. A missed conversion would be subtle and hardware/firmware dependent.
- Buffer-length risk: stats formatters use `scnprintf`, but repeatedly compute `buf + len` and `buf_len - len`; if `len` exceeds `buf_len`, unsigned underflow would be dangerous. The final terminator handling only clamps after formatting.
- Version skew risk: operation tables contain many shared and version-specific callbacks. Assigning a callback to the wrong firmware version can expose unsupported commands or wrong layouts.
- Input validation is limited. MAC pointer checks exist for ADDBA/DELBA paths, but many other generators assume non-null argument structs and valid lengths.
- `ath10k_wmi_10_4_gen_tdls_peer_update()` sizes a flexible channel payload from `cap->peer_chan_len`; correctness depends on the struct’s embedded placeholder layout and caller-provided channel data.
- `ath10k_wmi_barrier()` depends on echo completion and timeout behavior; firmware echo handling is part of correctness.

Study notes:
- Treat this file as the firmware-version dispatch layer for WMI. Start by reading the `struct wmi_ops` assignments, then map individual callbacks back to their generator/parser functions.
- Compare 10.2.4 and 10.4 differences carefully: subtype mappings, debug log command width, extended stats, TDLS support, TPC command variants, and added radar/per-TID configuration.
- Stats paths are diagnostic text emitters over driver-owned parsed stats lists, protected by `ar->data_lock`.
- Attach/detach lifecycle also owns completions, work items, optional management-TX-by-reference tracking, and cleanup of pending DMA-mapped management frames.
