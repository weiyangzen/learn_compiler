## `sources/bpf-next/drivers/net/wireless/ath/ath12k/ce.c`
- Purpose: copy-engine (CE) pipe lifecycle and datapath glue. It allocates CE rings, initializes HAL SRNGs, posts RX buffers, sends TX descriptors, reaps completions, exposes service/poll entrypoints, and cleans up on shutdown/recovery.
- Important symbols/config:
  - `ath12k_ce_rx_buf_enqueue_pipe()`, `ath12k_ce_rx_post_pipe()`: allocate/map SKBs and push RX buffers into destination rings.
  - `ath12k_ce_completed_recv_next()`, `ath12k_ce_recv_process_cb()`: consume status-ring completions, unmap DMA, validate lengths, queue SKBs to pipe `recv_cb`, then replenish.
  - `ath12k_ce_completed_send_next()`, `ath12k_ce_send_done_cb()`: reap TX completions from source rings and free/unmap SKBs.
  - `ath12k_ce_init_ring()`: configures `hal_srng_params`; interrupt thresholds depend on `CE_ATTR_DIS_INTR`.
  - `ath12k_ce_alloc_ring()/free_pipes()`: coherent descriptor allocation aligned by `CE_DESC_RING_ALIGN`.
  - `ath12k_ce_send()`: posts source descriptors; for interrupt-disabled CEs it polls completion when usage exceeds `ATH12K_CE_USAGE_THRESHOLD`.
  - Shadow-reg path: `ath12k_ce_shadow_config()` and `ath12k_ce_get_shadow_config()`.
- Dependencies:
  - HAL SRNG APIs (`ath12k_hal_srng_*`, CE descriptor setters/getters).
  - HIF MSI helpers (`ath12k_hif_get_user_msi_vector`, `ath12k_hif_get_msi_address`, `ath12k_hif_get_ce_msi_idx`).
  - Core state in `struct ath12k_base`, timer `rx_replenish_retry`, skb control blocks from `core.h`, logging from `debug.h`.
- Integration role: this is the low-level host<->firmware transport under higher layers like HTC/WMI/DP. `ath12k_core_qmi_firmware_ready()` in `core.c` calls `ath12k_ce_init_pipes()`, and crash recovery calls `ath12k_ce_cleanup_pipes()`.
- Risks:
  - Locking is delicate: global `ab->ce.ce_lock` plus per-SRNG `srng->lock`; ordering is consistent here and important.
  - RX buffer accounting relies on `rx_buf_needed` and ring indices staying coherent.
  - Allocation failure or DMA map failure triggers retry timer; persistent low-memory conditions can defer receive progress.
  - Partial allocation/init comments note missing rollback sophistication.
- Study notes:
  - Track three ring roles per CE pipe: `src_ring`, `dest_ring`, `status_ring`.
  - Note the asymmetry: RX completion is read from `status_ring` but SKB ownership is stored in `dest_ring->skb[]`.
  - Interrupt-disabled CEs use polling, not IRQ-driven reclamation.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/ce.h`
- Purpose: CE constants, shared pipe/ring structures, and CE public API declarations.
- Important symbols/config:
  - Flags: `CE_ATTR_BYTE_SWAP_DATA`, `CE_ATTR_DIS_INTR`.
  - Ring helpers: `CE_RING_IDX_INCR`, `CE_DESC_RING_ALIGN`, `ATH12K_CE_RX_POST_RETRY_JIFFIES`.
  - Shared FW-facing config structs: `service_to_pipe`, `ce_pipe_config`.
  - Host-only metadata: `ce_attr`, `ath12k_ce_ring`, `ath12k_ce_pipe`, `ath12k_ce`.
- Dependencies:
  - Uses kernel DMA/SKB/spinlock/work/timer types through included headers elsewhere.
  - `ath12k_ce_pipe.recv_cb` couples CE RX completions to upper-layer packet handlers.
- Integration role: defines the ABI between CE implementation and the rest of ath12k; also includes structures explicitly shared with firmware/QMI startup messaging.
- Risks:
  - `ce_pipe_config` and related shared structs are firmware-facing, so layout/endian stability matters.
  - `ath12k_ce_ring.skb[]` is a flexible array carrying host ownership state parallel to HW ring entries.
- Study notes:
  - `nentries_mask` assumes power-of-two ring sizing.
  - `ath12k_ce.ce_lock` protects all CE pipe rings globally, not per-pipe.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/cmn_defs.h`
- Purpose: small common sizing constants for radios/devices/links.
- Important symbols/config:
  - `MAX_RADIOS`, `ATH12K_MAX_DEVICES`, `ATH12K_GROUP_MAX_RADIO`.
  - `ATH12K_SCAN_MAX_LINKS`, `ATH12K_NUM_MAX_LINKS`.
  - `MAX_MU_GROUP_ID`.
- Dependencies: `IEEE80211_MLD_MAX_NUM_LINKS` from mac80211.
- Integration role: feeds array dimensions and group/link accounting used broadly in `core.h` and related code.
- Risks: these are compile-time topology limits; changing them affects many structure layouts.
- Study notes: `ATH12K_NUM_MAX_LINKS` intentionally adds extra scan links beyond MLD link count.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/core.c`
- Purpose: main device/core lifecycle orchestration: firmware/board data loading, suspend/resume, recovery/reset, hardware grouping/MLO coordination, workqueue/timer setup, SOC/PDEV bring-up and teardown.
- Important symbols/config:
  - Module params: `ath12k_debug_mask`, `ath12k_ftm_mode`.
  - Memory profiles: `ath12k_mem_profile_based_param[]` keyed by `enum ath12k_qmi_mem_mode`.
  - Firmware/board helpers: `ath12k_core_create_*board_name()`, `ath12k_core_firmware_request()`, `ath12k_core_fetch_bdf()`, `ath12k_core_fetch_regdb()`, `ath12k_core_parse_bd_ie_board()`.
  - Power-state path: `ath12k_core_suspend*()`, `ath12k_core_resume*()`, `ath12k_core_continue_suspend_resume()`.
  - Start path: `ath12k_core_soc_create()`, `ath12k_core_start()`, `ath12k_core_qmi_firmware_ready()`, `ath12k_core_hw_group_start()`.
  - Recovery path: `ath12k_core_pre_reconfigure_recovery()`, `ath12k_core_post_reconfigure_recovery()`, `ath12k_core_reconfigure_on_crash()`, `ath12k_core_restart()`, `ath12k_core_reset()`.
  - Grouping/MLO: `ath12k_core_hw_group_assign()`, `ath12k_core_hw_group_create()`, `ath12k_core_hw_group_set_mlo_capable()`, `ath12k_core_mlo_setup()`.
- Dependencies:
  - Broadly depends on HIF/QMI/WMI/HTC/HAL/DP/MAC/debugfs/thermal/ACPI/coredump modules.
  - DT/OF graph and SMBIOS/DMI parsing for grouping and board-variant discovery.
  - Synchronization with `core_lock`, per-group `ag->mutex`, `base_lock`, completions, and workqueues.
- Integration role:
  - This is the top-level coordinator connecting transport (`ce`, `hif`, `htc`), control (`qmi`, `wmi`), datapath (`dp`), and mac80211 registration.
  - Hardware groups aggregate one or more `ath12k_base` instances into one mac80211-visible unit and coordinate MLO and recovery sequencing.
- Risks:
  - Recovery is highly stateful; many completions, flags, and counts (`reset_count`, `fail_cont_count`, `num_started`) must stay consistent.
  - Group start/stop interleaves per-device and per-group locks; wrong ordering would deadlock.
  - Board-data parsing walks packed IE blobs with length/padding checks; malformed firmware assets fail hard.
  - Reset flow intentionally returns early while waiting for partner devices; subtle group refcount bugs would strand recovery.
- Study notes:
  - Read in phases: firmware asset selection, group assignment, boot/start sequence, then crash/recovery sequence.
  - `ath12k_core_qmi_firmware_ready()` is the main post-QMI transition into full device bring-up.
  - `ath12k_core_to_group_ref_get/put()` are central to coordinating multi-device recovery/start readiness.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/core.h`
- Purpose: central ath12k data model and cross-module inline helpers/constants.
- Important symbols/config:
  - Major top-level structs: `ath12k_base`, `ath12k`, `ath12k_hw`, `ath12k_hw_group`, `ath12k_pdev`, `ath12k_vif`, `ath12k_sta`, `ath12k_board_data`, `ath12k_fw_stats*`.
  - Transport metadata: `ath12k_skb_cb`, `ath12k_skb_rxcb`, `ATH12K_SKB_CB()`, `ATH12K_SKB_RXCB()`.
  - State enums: firmware mode, hardware state, scan state, group/dev flags, BDF search mode, crypto mode.
  - Timeouts/limits: reset timeouts, MLO peer caps, channel frequency bounds, management queue caps.
  - Helper mappings: `ath12k_tid_to_ac()`, `ath12k_core_create_firmware_path()`, bus/string/device-group accessors.
- Dependencies:
  - Includes almost every major ath12k header plus kernel/mac80211 types.
  - Many structure fields embed types from WMI/QMI/HAL/DP/thermal/debug/coredump.
- Integration role: this is the shared schema tying all ath12k subsystems together. Most C files in this subset rely on these structure layouts and inline conversions.
- Risks:
  - Structure size/layout is critical for driver-private storage in mac80211 (`drv_priv`) and for flexible-array patterns.
  - Some comments note invariants rather than enforcing them, e.g. `ab->dp` validity or `ath12k_vif.chanctx` FIXME.
  - Many flags/completions/waitqueues mean state transitions depend heavily on consistent use across files.
- Study notes:
  - Start by understanding `ath12k_base` versus `ath12k` versus `ath12k_hw_group`.
  - `ath12k_base` owns device-global transport/firmware state; `ath12k` is per-radio/mac80211-facing state; `ath12k_hw_group` is multi-device aggregation.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/coredump.c`
- Purpose: tiny coredump bridge between crash handling and Linux `devcoredump`.
- Important symbols/config:
  - `ath12k_coredump_get_dump_type()`: maps QMI target memory region types to dump TLV types, skipping BDF/CALDB and flagging unknown types as `FW_CRASH_DUMP_TYPE_MAX`.
  - `ath12k_coredump_upload()`: submits `ab->dump_data` to `dev_coredumpv()` and relinquishes ownership.
  - `ath12k_coredump_collect()`: delegates collection to HIF via `ath12k_hif_coredump_download()`.
- Dependencies: HIF download implementation, `devcoredump`, `ath12k_base.dump_work/dump_data`.
- Integration role: used by recovery in `core.c` (`ath12k_coredump_collect()` before reset) and by background upload work item.
- Risks:
  - Ownership transfer is explicit; double-use of `ab->dump_data` after `dev_coredumpv()` would be invalid.
  - Unknown target memory types return a sentinel, so callers must filter appropriately.
- Study notes: this file is intentionally narrow; actual dump population happens elsewhere.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/coredump.h`
- Purpose: coredump binary-format definitions and compile-time feature gating.
- Important symbols/config:
  - Dump version `ATH12K_FW_CRASH_DUMP_V2`.
  - `enum ath12k_fw_crash_dump_type`.
  - Packed on-wire/binary structs: `ath12k_tlv_dump_data`, `ath12k_dump_file_data`.
  - `CONFIG_ATH12K_COREDUMP` stubs for disabled builds.
- Dependencies: uses QMI memory-region enum in function declarations, `guid_t`, packed little-endian fields.
- Integration role: defines the dump file ABI emitted via `devcoredump` and consumed by collection/upload code.
- Risks:
  - Packed binary layout is ABI-sensitive; field order and sizes matter for post-processing tools.
  - Comment in `ath12k_tlv_dump_data` still references `ath11k_fw_crash_dump_type`, a naming carryover worth noting during code archaeology.
- Study notes: `ath12k_dump_file_data.data[]` is the envelope for concatenated TLVs.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dbring.c`
- Purpose: direct-buffer ring management for DMA-to-host producer modules such as spectral capture.
- Important symbols/config:
  - `ath12k_dbring_bufs_replenish()`: aligns payload, DMA-maps it, allocates IDR slot, writes refill descriptor with cookie encoding pdev/buf id.
  - `ath12k_dbring_fill_bufs()`: bulk prefill based on SRNG free entries and ring capacity.
  - `ath12k_dbring_wmi_cfg_setup()`: advertises ring base/head/tail addresses and behavior to firmware.
  - `ath12k_dbring_buf_setup()` / `ath12k_dbring_srng_setup()`: initialize buffer sizing and underlying SRNG.
  - `ath12k_dbring_buffer_release_event()`: WMI event consumer; validates counts, resolves `buf_id` via cookie, unmaps, invokes module handler, zeroes and replenishes the buffer.
  - Cleanup: `ath12k_dbring_srng_cleanup()`, `ath12k_dbring_buf_cleanup()`.
- Dependencies:
  - HAL SRNG and RX buffer helpers.
  - DP SRNG setup/cleanup (`ath12k_dp_srng_setup`).
  - WMI direct-buffer ring config and release event schemas.
  - IDR for host buffer tracking.
- Integration role: sits between firmware DMA release events and module-specific consumers. Visible switch currently only recognizes `WMI_DIRECT_BUF_SPECTRAL`.
- Risks:
  - `ath12k_dbring_fill_bufs()` returns remaining unfilled entries, not a conventional 0/-errno success code; callers must know this contract.
  - `ath12k_dbring_buffer_release_event()` silently continues if an IDR lookup misses, which can hide bookkeeping drift.
  - Replenish after handler ignores return value in release path.
- Study notes:
  - Cookie packing is important: pdev identity and buffer ID ride in hardware descriptors.
  - Locking uses SRNG lock plus separate `idr_lock`.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/dbring.h`
- Purpose: direct-buffer ring types and API surface.
- Important symbols/config:
  - `ath12k_dbring_element`: tracked host buffer with DMA address.
  - `ath12k_dbring_data`: payload plus release-event metadata passed to module handler.
  - `ath12k_dbring_buf_release_event`, `ath12k_dbring_cap`, `ath12k_dbring`.
  - Public setup/cleanup/event functions.
- Dependencies: `dp.h`, IDR/spinlock/kernel types, WMI metadata structs.
- Integration role: provides the contract between ring setup code, release-event parsing, and module handlers.
- Risks:
  - `ath12k_dbring.handler` callback owns interpretation of opaque payload bytes; wrong module/ring pairing would misparse DMA data.
  - Capability values (`min_buf_sz`, `min_buf_align`) come from firmware/target state and directly shape allocations.
- Study notes: `refill_srng` is the core HW object; everything else is host bookkeeping around it.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debug.c`
- Purpose: logging wrappers and optional debug dump helpers.
- Important symbols/config:
  - Always-on: `ath12k_info()`, `ath12k_err()`, `__ath12k_warn()`.
  - `CONFIG_ATH12K_DEBUG` only: `__ath12k_dbg()` and `ath12k_dbg_dump()`.
  - `ath12k_dbg_dump()` formats 16-byte hex lines via `hex_dump_to_buffer`.
- Dependencies: Linux device logging, exported symbols for other modules, global `ath12k_debug_mask`.
- Integration role: standardizes how all ath12k files emit logs and gate verbose output.
- Risks:
  - Debug prints can be hot-path expensive when enabled.
  - `__ath12k_dbg()` accepts `ab == NULL` and falls back to raw `printk`, which broadens call sites but loses device context.
- Study notes: verbose tracing is mask-gated in macro layer from `debug.h`, not inside every call site.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debug.h`
- Purpose: debug-mask definitions, logging macros, and conditional prototypes.
- Important symbols/config:
  - `enum ath12k_debug_mask` includes CE/DP/WMI/etc. categories and `ATH12K_DBG_ANY`.
  - Macros `ath12k_warn`, `ath12k_hw_warn`, `ath12k_dbg`, `ath12k_generic_dbg`.
  - Extern module params: `ath12k_debug_mask`, `ath12k_ftm_mode`.
  - `CONFIG_ATH12K_DEBUG` stubs compile out debug helpers cleanly.
- Dependencies: `trace.h`, device/core types.
- Integration role: lightweight front-end used everywhere to gate or normalize logs.
- Risks:
  - Macro-based gating means side effects in debug arguments would still execute before the macro if written incorrectly; current call sites appear straightforward.
- Study notes: `ath12k_dbg()` checks the mask before calling `__ath12k_dbg()`, minimizing formatting cost.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs.c`
- Purpose: debugfs control/inspection endpoints for firmware crash simulation, radar simulation, TPC stats, extended RX stats, link stats, device DP stats, and firmware stats.
- Important symbols/config:
  - Control files:
    - `simulate_fw_crash`: supports `assert` by sending `ath12k_wmi_force_fw_hang_cmd()`.
    - `dfs_simulate_radar`: calls `ath12k_wmi_simulate_radar()`.
    - `ext_rx_stats`: toggles monitor TLV filter programming via `ath12k_dp_tx_htt_rx_filter_setup()`.
    - `tpc_stats_type`: selects `enum wmi_halphy_ctrl_path_stats_id`.
  - Readout paths:
    - TPC: `ath12k_open_tpc_stats()`, `ath12k_tpc_stats_fill()/print()/fill_pream()/get_rate()`.
    - Link stats: `ath12k_open_link_stats()`.
    - Device DP stats: `ath12k_debugfs_dump_device_dp_stats()`.
    - FW stats: `vdev_stats`, `beacon_stats`, `pdev_stats`.
  - Registration: `ath12k_debugfs_soc_create/destroy()`, `ath12k_debugfs_register/unregister()`, `ath12k_debugfs_pdev_create()`, `ath12k_debugfs_op_vif_add()`.
- Dependencies:
  - Heavy coupling to WMI/DP/mac80211/wiphy locking/debugfs and numerous rate/TPC constants from `debugfs.h`.
  - Uses `ath12k_fw_stats_*` helpers from `core.c`.
- Integration role:
  - Provides operator/developer observability and fault injection around running radios and SOC-wide state.
  - Bridges per-radio (`ar`) and per-device (`ab`) diagnostics into debugfs hierarchy.
- Risks:
  - Several debugfs open paths allocate large temporary buffers and synchronously wait for firmware responses.
  - TPC/rate formatting logic is complex and table-driven; easy place for indexing mistakes during future feature expansion.
  - `ext_rx_stats` mutates monitor-ring filters live and depends on hardware state/rxdma configuration.
- Study notes:
  - The TPC path is the densest logic here; it converts firmware tables into human-readable power matrices by preamble/NSS/chain.
  - Registration layout distinguishes SOC-level debugfs (`ab->debugfs_soc`) from per-radio directories.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs.h`
- Purpose: debugfs API declarations plus TPC/debug constants when `CONFIG_ATH12K_DEBUGFS` is enabled.
- Important symbols/config:
  - Public registration helpers and inline accessors `ath12k_debugfs_is_extd_rx_stats_enabled()` / `ath12k_debugfs_rx_filter()`.
  - TPC-related constants: rate counts, NSS counts, buffer sizes, invalid/max power sentinels, `MODULATION_LIMIT`.
  - Enums: `wmi_tpc_pream_bw`, `ath12k_debug_tpc_stats_ctl_mode`, `ath12k_debug_tpc_stats_support_modes`.
  - Disabled-build stubs.
- Dependencies: references debug fields in `struct ath12k`, WMI enums, kernel `HZ`.
- Integration role: compile-time interface between generic driver code and optional debugfs feature set.
- Risks:
  - This header embeds policy constants used by nontrivial formatting logic in `debugfs.c`; mismatches with firmware semantics would skew displayed TPC values.
  - `TPC_STATS_WAIT_TIME` is defined twice identically; harmless here but a maintenance smell.
- Study notes: most of the TPC matrix semantics live in this header’s enums/constants, not just in the C implementation.
