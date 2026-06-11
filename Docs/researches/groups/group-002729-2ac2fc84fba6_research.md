## `sources/bpf-next/drivers/net/wireless/ath/ath11k/ahb.c`
- Purpose: AHB platform/bus glue for ath11k. It matches DT compatibles, selects HIF/PCI-op variants by `hw_rev`, powers firmware via `remoteproc`, maps memory/MSI resources, configures CE and datapath IRQs, and owns probe/remove/shutdown sequencing.
- Important symbols/config: `ath11k_ahb_of_match`; `irq_name[]` and `enum ext_irq_num` define the IRQ namespace shared with platform IRQ lookup; WCN6750-specific windowed register access (`ath11k_ahb_get_window_start_wcn6750`, `*_window_{read,write}32`) and hybrid-bus MSI setup (`ath11k_ahb_setup_msi_resources`) bridge AHB-hosted devices to PCI-like datapath code; `ath11k_ahb_hif_ops_ipq8074` vs `ath11k_ahb_hif_ops_wcn6750` switch whole transport behavior.
- Dependencies: Linux platform/OF/remoteproc/IOMMU/SMEM APIs plus ath11k core/HIF/QMI/HAL/CE/PCIC code. It relies heavily on `ab->hw_params` from `core.c` for CE counts, ring masks, CE IE register addresses, firmware-memory model, suspend support, and hybrid-bus behavior.
- Integration role: This is the top-level constructor/destructor for AHB devices. Probe flows through `ath11k_core_alloc` -> `ath11k_core_pre_init` -> resource setup -> CE/HAL setup -> `ath11k_core_init` -> IRQ registration. Suspend/resume for WCN6750 uses SMEM SMP2P messages and CE wake IRQs. Removal tears down QMI/core/debugfs/firmware resources in bus-aware order.
- Risks: `ath11k_ahb_config_ext_irq()` logs `request_irq()` failures but does not unwind or fail the function, so callers can proceed with partially configured external IRQs. IRQ/resource setup spans many subsystems; ordering mistakes would be high impact. The suspend path assumes `device_may_wakeup()` and valid wake IRQ indexing into PCI-style CE IRQ constants even on hybrid AHB hardware.
- Study notes: Trace `ath11k_ahb_probe()` first, then `ath11k_ahb_config_irq()`, then WCN6750-only branches (`hybrid_bus_type`, MSI helpers, static window access, SMP2P suspend/resume). The CE/external IRQ split is central to understanding runtime servicing.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/ahb.h`
- Purpose: Small private header for AHB-specific per-device state and suspend/recovery constants.
- Important symbols/config: `ATH11K_AHB_RECOVERY_TIMEOUT`; SMP2P bitfield masks `ATH11K_AHB_SMP2P_SMEM_*`; `enum ath11k_ahb_smp2p_msg_id` with power-save enter/exit values; `struct ath11k_ahb` stores `rproc`, firmware/IOMMU mapping state, and SMEM state handle/sequence number.
- Dependencies: Extends `struct ath11k_base` through `drv_priv`; requires remoteproc, IOMMU, and Qualcomm SMEM state types.
- Integration role: Backing storage for `ath11k_ahb_priv(ab)` used throughout `ahb.c` for firmware-memory setup, remoteproc boot/shutdown, and WoW suspend/resume signaling.
- Risks: The `seq_no` is only `unsigned short`; wrap is probably acceptable but not handled explicitly here. The private struct is bus-specific, so misuse from non-AHB paths would be invalid.
- Study notes: Read alongside `ath11k_core_alloc()` and `ath11k_ahb_probe()` to see how `drv_priv` is sized and populated.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/ce.c`
- Purpose: Copy Engine implementation for host<->firmware transport rings: CE topology tables, ring allocation/setup, TX/RX descriptor handling, completion processing, shadow-register workarounds, and buffer replenishment.
- Important symbols/config: `ath11k_host_ce_config_*[]` are hardware-specific CE layouts and callbacks; `ath11k_ce_send()` posts TX descriptors; `ath11k_ce_recv_process_cb()` and `ath11k_ce_tx_process_cb()` drain completions; `ath11k_ce_init_ring()` programs HAL SRNG params including MSI thresholds; `ath11k_ce_get_shadow_config()` composes CE shadow-register config after non-CE SRNGs.
- Dependencies: HAL SRNG APIs, HTC/WMI/DP callbacks, DMA mapping, sk_buffs, timers, and `ab->hw_params` for ring counts, CE attributes, shadow-register support, and credit-flow quirks.
- Integration role: This is the low-level transport substrate used by core/HIF startup. `ath11k_core_qmi_firmware_ready()` initializes CE pipes, `ahb.c`/PCI code wires CE interrupts, and HTC/WMI/HTT traffic flows through CE callbacks defined in the per-hardware config tables.
- Risks: Buffer ownership is subtle: RX completions unmap then hand SKBs to callbacks, while retry logic relies on `rx_replenish_retry`. Interrupt-disabled CEs depend on polling thresholds (`ATH11K_CE_USAGE_THRESHOLD`), so completion starvation is possible if callers do not keep servicing them. Shadow-timer workaround is hard-coded to CE4.
- Study notes: Follow one RX path end-to-end: `ath11k_ce_rx_post_pipe()` -> firmware fills buffer -> status ring -> `ath11k_ce_completed_recv_next()` -> callback. Then compare with TX in `ath11k_ce_send()` and `ath11k_ce_completed_send_next()`.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/ce.h`
- Purpose: Public CE definitions shared across ath11k transport/core code.
- Important symbols/config: CE feature flags (`CE_ATTR_BYTE_SWAP_DATA`, `CE_ATTR_DIS_INTR`, `CE_ATTR_FLAGS`), pipe direction constants (`PIPEDIR_*`), register addresses for CE interrupt enable registers, `struct service_to_pipe` and `struct ce_pipe_config` shared with firmware, plus runtime structures `ath11k_ce_ring`, `ath11k_ce_pipe`, and `ath11k_ce`.
- Dependencies: Linux DMA/SKB/tasklet primitives and ath11k HP timer/shadow infrastructure via included types.
- Integration role: `core.h` embeds `struct ath11k_ce`; hardware tables in `ce.c` and hardware params in `core.c` point at these structures; QMI startup sends `ce_pipe_config`/`service_to_pipe` equivalents to firmware.
- Risks: Several structs are ABI-like with firmware (`service_to_pipe`, `ce_pipe_config`), so layout/endianness changes are unsafe. `CE_COUNT_MAX` bounds all pipe arrays even though actual count varies by hardware.
- Study notes: The comments are useful: they clarify host-relative pipe directions and the src/dest/status ring indexing invariants.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/cfr.c`
- Purpose: CFR capture feature implementation: direct-buffer ring setup, WMI TX-event and DBR-event correlation, relayfs export, per-peer/unassociated-peer control, and debugfs knobs.
- Important symbols/config: `ath11k_cfr_correlate_and_relay()` is the core state machine joining DBR and TX events by PPDU ID; `ath11k_cfr_process_data()` parses DMA headers and holds/releases DBR buffers; `ath11k_process_cfr_capture_event()` matches WMI correlation info back to LUT entries by DMA address; `ath11k_cfr_send_peer_cfr_capture_cmd()` translates user config to firmware enums and tracks peer-count limits.
- Dependencies: Relayfs/debugfs, WMI, direct-buffer ring APIs, RCU for vdev->radio lookup, SKB-like ring buffers, and `ab->hw_params.cfr_*` sizing knobs from `core.c`.
- Integration role: Optional feature gated by firmware service bits and hardware params. `core.c` calls `ath11k_cfr_init/deinit`; DBR events come through `dbring.c`; peer configuration is exposed through debugfs and per-peer state in `struct ath11k_sta`.
- Risks: Correlation is stateful and timing-sensitive; stale held DBR buffers are reclaimed only by heuristics in `ath11k_cfr_free_pending_dbr_events()`. LUT matching for TX events is by DMA address scan, O(n) over LUT size. Debugfs parsing for unassociated peers is permissive and operationally easy to misuse.
- Study notes: Understand three data structures together: LUT entry, CFR header metadata, and DBR ring element. The release path differs depending on whether DBR or TX event arrives first.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/cfr.h`
- Purpose: CFR feature ABI and state definitions.
- Important symbols/config: capture ring constants (`ATH11K_CFR_NUM_*`), limits (`ATH11K_MAX_CFR_ENABLED_CLIENTS`, `CFR_MAX_LUT_ENTRIES`), relay header magic/version fields, DMA-header bitfields (`CFIR_DMA_HDR_INFO*`), `struct ath11k_cfr_peer_tx_param`, packed metadata/header structs exported to userspace, LUT/unassociated-peer tables, and `struct ath11k_cfr`.
- Dependencies: Direct-buffer ring definitions and WMI enums/types; many APIs are compiled away under `CONFIG_ATH11K_CFR`.
- Integration role: Provides both runtime state embedded in `struct ath11k` and the wire/layout contracts used by `cfr.c`, DBR handling, and WMI event parsing.
- Risks: Packed metadata/header layout is effectively userspace-visible output; silent format changes would break consumers. The config stubs under `#else` return success/no-op, so callers must not assume CFR actually exists unless both Kconfig and runtime capability are present.
- Study notes: The header clearly separates three domains: firmware event input, exported capture file format, and internal correlation/LUT state.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/core.c`
- Purpose: Driver-wide orchestration: hardware parameter table, firmware/board-file selection, SOC/PDEV lifecycle, suspend/resume policy, recovery/reset flows, and common allocation/start/stop helpers.
- Important symbols/config: `ath11k_hw_params[]` is the central per-chip configuration table; `ath11k_pm_quirk_table` and `ath11k_core_pm_notify()` pick runtime PM policy; `ath11k_core_qmi_firmware_ready()` is the main post-QMI bring-up path; `ath11k_core_start()/stop()`, `ath11k_core_pdev_create()/destroy()`, and reset workers (`ath11k_core_restart`, `ath11k_core_reset`) define lifecycle boundaries; board/regdb fetch logic is in `ath11k_core_fetch_*`.
- Dependencies: Nearly every subsystem: QMI, HIF, HTC, WMI, DP, CE, mac80211, debugfs, thermal, spectral, CFR, coredump, DMI/DT/firmware loader, remoteproc-aware power-up via HIF ops.
- Integration role: This is the center of the driver. Bus-specific code allocates `ath11k_base` and sets HIF ops; core then selects hardware params, boots firmware, constructs radios, handles crash recovery, and coordinates suspend/resume and board data loading.
- Risks: `ath11k_hw_params[]` is effectively a hardware contract table; wrong flags ripple into CE layout, interrupt model, firmware memory handling, and optional features. Recovery/reset code is highly concurrent and completion-heavy; failures can wedge the device or suppress future resets via fail counters. Board-data fallback logic is intricate and easy to misread.
- Study notes: Start with `ath11k_core_alloc()` and `ath11k_core_qmi_firmware_ready()`. For hardware understanding, compare the `ath11k_hw_params[]` entries for IPQ8074, WCN6750, and IPQ5018; that explains many later transport branches.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/core.h`
- Purpose: Main shared driver header defining global enums, per-device/per-radio structures, feature flags, firmware/board metadata, and public core APIs.
- Important symbols/config: `struct ath11k_base` is the SOC-wide anchor; `struct ath11k` is per-radio runtime state; `enum ath11k_hw_rev`, `enum ath11k_dev_flags`, PM/recovery constants, skb control blocks (`ATH11K_SKB_CB`, `ATH11K_SKB_RXCB`), BDF/SMBIOS definitions, and many feature-specific embedded states (`ce`, `wow`, `thermal`, `spectral`, `cfr`, firmware stats).
- Dependencies: Pulls in almost every ath11k subsystem header and many Linux networking/kernel interfaces.
- Integration role: Shared schema for all `.c` files in this subset. `core.c` populates the structures, bus code stores IRQs/resources in them, CE/DBR/CFR/debug code hangs feature state off them, and inline helpers normalize firmware-path generation and bus-name formatting.
- Risks: This header mixes transport, firmware, mac80211, recovery, and debug state, so field lifetime/locking rules are easy to violate. Several fields are guarded by specific mutex/spinlock comments; ignoring them would be dangerous.
- Study notes: The comments on lock protection are valuable. For navigation, separate SOC-wide `ath11k_base` concerns from per-radio `ath11k` concerns before reading call paths.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/coredump.c`
- Purpose: Minimal coredump glue: map firmware region types to ath11k dump types, trigger HIF-side dump collection, and upload completed dumps via `dev_coredumpv`.
- Important symbols/config: `ath11k_coredump_get_dump_type()`, `ath11k_coredump_collect()`, `ath11k_coredump_upload()`.
- Dependencies: `devcoredump` API and HIF-provided dump download routine (`ath11k_hif_coredump_download`).
- Integration role: Used by reset/recovery code in `core.c`; dump memory is collected before reconfiguration and uploaded asynchronously on `dump_work`.
- Risks: `dev_coredumpv()` takes ownership of `ab->dump_data`; callers must respect that transfer. Only some region types are surfaced, with BDF/CALDB explicitly ignored.
- Study notes: The interesting logic is elsewhere, likely in HIF-specific dump collection; this file is mostly dispatch/ownership handling.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/coredump.h`
- Purpose: Coredump format definitions and feature-gated API declarations.
- Important symbols/config: dump format version `ATH11K_FW_CRASH_DUMP_V2`, `enum ath11k_fw_crash_dump_type`, packed TLV wrapper `ath11k_tlv_dump_data`, and packed top-level file header `ath11k_dump_file_data` with magic, IDs, GUID, timestamps, and flexible payload.
- Dependencies: Used by core/HIF/coredump code; functionality compiles away under `CONFIG_DEV_COREDUMP`.
- Integration role: Defines the binary format uploaded to the kernel coredump facility and the interfaces called from recovery code.
- Risks: These packed structs are ABI-like dump format contracts; field changes affect tooling. The stubbed no-op implementations under disabled Kconfig mean recovery still compiles but produces no dump.
- Study notes: The format is versioned and TLV-based, suggesting extensible multi-region dumps.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dbring.c`
- Purpose: Generic direct-buffer ring manager used by spectral/CFR: allocate host buffers, map them for RXDMA refill rings, configure WMI DBR parameters, process release events, and recycle buffers.
- Important symbols/config: `ath11k_dbring_bufs_replenish()` maps and posts one buffer while assigning an IDR `buf_id` cookie; `ath11k_dbring_fill_bufs()` bulk-populates a ring; `ath11k_dbring_wmi_cfg_setup()` sends firmware-facing ring config; `ath11k_dbring_buffer_release_event()` is the hot path that decodes released cookies, unmaps buffers, calls module handlers, and replenishes unless the handler returns HOLD.
- Dependencies: HAL SRNG, DP SRNG setup/cleanup, WMI DMA-ring config, IDR, DMA mapping, debugfs DBR tracing, plus module-specific handlers from spectral/CFR.
- Integration role: Common substrate beneath CFR and spectral capture. `cfr.c` uses it to manage CFR direct buffers; release events arrive from firmware and are routed to the right per-module ring/handler.
- Risks: Buffer lifetime crosses firmware, DMA, IDR, and optional handler-held states; misuse leads to leaks or double reuse. The handler return contract is important: HOLD suppresses immediate replenishment. `ath11k_dbring_validate_buffer()` relies on a magic fill pattern to detect untouched payloads, which is heuristic rather than a formal integrity check.
- Study notes: The cookie packs `pdev_idx` and `buf_id`; understanding that encoding helps connect release events back to the right buffer and radio.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dbring.h`
- Purpose: Public direct-buffer ring structures and APIs.
- Important symbols/config: `ath11k_dbring_element`, `ath11k_dbring_data`, release-event wrapper structs, capability struct `ath11k_dbring_cap`, and runtime `struct ath11k_dbring` containing refill SRNG, IDR, buffer sizing/alignment, and event handler.
- Dependencies: Depends on WMI and DP SRNG types.
- Integration role: Shared between generic DBR code and feature modules like CFR/spectral. `struct ath11k_cfr` embeds one `ath11k_dbring`.
- Risks: Handler semantics are underspecified here and only clear from `dbring.c`; consumers must know that nonzero/HOLD affects replenishment. `bufs_max` is derived from SRNG sizing, so mismatched caps could create subtle resource pressure.
- Study notes: Read with `dbring.c`; the header gives the data model, the `.c` file gives lifetime rules.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debug.c`
- Purpose: Logging implementation for info/error/warn and optional debug/hexdump tracing.
- Important symbols/config: `ath11k_info`, `ath11k_err`, `ath11k_warn`; under `CONFIG_ATH11K_DEBUG`, `__ath11k_dbg` gates debug messages by `ath11k_debug_mask` and always emits tracepoints, while `ath11k_dbg_dump` formats 16-byte hex lines and also pushes tracing data.
- Dependencies: Kernel logging, tracing hooks from `trace.h`, and `ath11k_debug_mask` defined in `core.c`.
- Integration role: Used everywhere in the driver for user-visible logs and tracepoint-backed debug diagnostics.
- Risks: Warn logging is rate-limited but info/error are not; noisy call sites could still spam logs. `ath11k_dbg_dump` can emit large buffers when enabled.
- Study notes: The split between console gating and unconditional tracepoint emission is useful when debugging performance-sensitive paths.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debug.h`
- Purpose: Debug/logging declarations, debug-mask taxonomy, and the `ath11k_dbg` wrapper macro.
- Important symbols/config: `enum ath11k_debug_mask` defines subsystems including `AHB`, `CE`, `CFR`, and `CFR_DUMP`; `ath11k_dbg_str()` maps masks to printable names; `ath11k_dbg` only calls `__ath11k_dbg` when either the runtime bitmask or the tracepoint backend is active.
- Dependencies: Pulls in tracing and debugfs declarations.
- Integration role: Shared instrumentation vocabulary across the driver. The mask enum aligns logs with subsystem ownership and makes debugfs/module-param control possible.
- Risks: No default in `ath11k_dbg_str()` is intentional for exhaustiveness, but callers still get `"<?>"` if an unknown value slips through. Under non-debug builds, debug functions become near-no-ops except trace gating in the macro.
- Study notes: The mask set is a useful roadmap for the codebase’s conceptual subsystems.
