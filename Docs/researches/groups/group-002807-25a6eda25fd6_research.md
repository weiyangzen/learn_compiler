## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dbg.c`
- Purpose: main firmware-dump implementation for iwlwifi. It builds both legacy dump files (`iwl_fw_error_dump_file()`) and newer INI/TLV-based dumps (`iwl_dump_ini_file_gen()`), then publishes them through `dev_coredumpsg()`.
- Important symbols/configuration: family-specific PRPH register range tables (`iwl_prph_dump_addr_*`), FIFO dump helpers (`iwl_fwrt_dump_rxf()`, `iwl_fwrt_dump_txf()`), region-iterator framework for INI dumps (`iwl_dump_ini_mem_ops`, `iwl_dump_ini_region_ops[]`), worker entrypoints (`iwl_fw_dbg_collect_desc()`, `iwl_fw_dbg_ini_collect()`, `iwl_fw_error_dump_wk()`), and monitor stop/restart logic (`iwl_fw_dbg_stop_restart_recording()`).
- Dependencies/integration: heavily depends on transport MMIO helpers (`iwl_trans_*`, `iwl_read/write_prph*`, `iwl_trans_read_mem_bytes()`), firmware capability/version gates (`fw_has_capa()`, `iwl_fw_lookup_notif_ver()`), dump format structs from `error-dump.h`, and runtime state in `struct iwl_fw_runtime` such as shared-memory config, paging DB, debug trigger state, and sanitize callbacks.
- Risks: manual size accounting is pervasive (`file_len`, `fifo_len`, `prph_len`, per-region `get_size()`), so mismatches between sizing and fill paths would corrupt dump layout; many iterators mutate device state (fence locking, FIFO read pointers, IMR-to-SRAM copies, reset handshakes) and assume correct ordering; worker-slot management uses bitmaps and delayed work, so stale `dump_data` or uncleared `active_wks` would block later dumps.
- Study notes: follow three paths separately: legacy dump build (`iwl_fw_error_dump_file()`), INI region collection (`iwl_dump_ini_trigger()` + `iwl_dump_ini_mem()`), and recording control (`iwl_fw_dbg_collect_sync()` + stop/restart helpers). Sanitization is intentionally late in some paths, after raw data is copied out.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dbg.h`
- Purpose: public interface and inline policy helpers for firmware debug collection, trigger handling, paging/D3 dump eligibility, and recording state.
- Important symbols/configuration: `struct iwl_fw_dump_desc`, `struct iwl_fw_dbg_params`, exported APIs like `iwl_fw_dbg_collect_desc()`, `iwl_fw_dbg_error_collect()`, `iwl_fw_start_dbg_conf()`, and trigger macros/helpers such as `iwl_fw_dbg_trigger_enabled()`, `iwl_fw_dbg_trigger_on()`, and `iwl_fw_dbg_trigger_simple_stop()`.
- Dependencies/integration: pulls in runtime state, dump/file format headers, command/TLV ABI headers, and uses `fw_has_capa()` plus transport state (`iwl_trans_dbg_ini_valid()`) to switch between legacy and INI behavior.
- Risks: several helpers mutate shared runtime state inline (`non_collect_ts_start[]`, error IDs, `dump.conf`, `rec_on`) and assume callers already hold the right external synchronization; the trigger macros require compile-time constant IDs and will fail hard on misuse.
- Study notes: this file is the policy layer for `dbg.c`; the most useful entrypoints are the trigger-window helpers, `iwl_fw_dbg_is_d3_debug_enabled()`, and `iwl_fw_dbg_is_paging_enabled()` because they explain why many dump paths are conditional.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/debugfs.c`
- Purpose: debugfs surface for manually triggering dumps, sending raw host commands, configuring host-event severities, inspecting firmware version/capability info, and driving periodic timestamp markers.
- Important symbols/configuration: macro-generated file-op wrappers (`FWRT_DEBUGFS_*`), writable handlers like `iwl_dbgfs_fw_dbg_collect_write()`, `iwl_dbgfs_send_hcmd_write()`, `iwl_dbgfs_enabled_severities_write()`, periodic marker workqueue `iwl_fw_timestamp_marker_wk()`, and seq-file implementation for `fw_info`.
- Dependencies/integration: calls directly into the debug core (`iwl_dbg_tlv_time_point()`, `iwl_fw_dbg_collect()`, `iwl_fw_send_timestamp_marker_cmd()`), transport send hooks (`fwrt->ops->send_hcmd`), and firmware metadata (`fw->ucode_capa.cmd_versions`, command-name lookup).
- Risks: `send_hcmd` accepts user-provided hex-encoded command payloads and relies on size/header consistency checks; debugfs read buffers are fixed-size stack/struct buffers, so outputs are intentionally bounded and could truncate future extensions; `fw_info` only dumps a few hard-coded capabilities plus all command-version entries.
- Study notes: `iwl_fwrt_dbgfs_register()` is the registration map; the seq-file path for `fw_info` is the easiest place to see how command-version metadata from firmware is surfaced to userspace.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/debugfs.h`
- Purpose: tiny compile-time wrapper around debugfs registration.
- Important symbols/configuration: `iwl_fwrt_dbgfs_register()` exists only under `CONFIG_IWLWIFI_DEBUGFS`; otherwise it becomes a no-op inline.
- Dependencies/integration: lets `init.c` call registration unconditionally without ifdefs.
- Risks: none beyond the obvious build-time feature split; behavior disappears entirely when debugfs support is off.
- Study notes: this header exists to keep runtime init code simple.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dhc-utils.h`
- Purpose: inline helpers to decode DHC command responses across notification-version differences.
- Important symbols/configuration: `iwl_dhc_resp_status()` and `iwl_dhc_resp_data()` switch between `struct iwl_dhc_cmd_resp` and `_v1` based on `iwl_fw_lookup_notif_ver(... DEBUG_HOST_COMMAND ...)`.
- Dependencies/integration: depends on firmware command-version tables (`img.c` lookup helpers), RX packet length helper, and DHC ABI structs from `api/dhc.h`.
- Risks: callers must pass a non-NULL packet and honor the returned `ERR_PTR(-EINVAL)` / `(u32)-1` error conventions; versioning is keyed off notification version, so bad command-version tables would decode the wrong wire layout.
- Study notes: this is a good example of the repo’s standard ABI-compatibility pattern: version check first, then strict payload-length validation.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/dump.c`
- Purpose: reads firmware/ROM error tables and emits human-readable kernel log diagnostics, separate from binary devcoredump generation.
- Important symbols/configuration: on-device error table layouts (`iwl_error_event_table`, `iwl_umac_error_event_table`, `iwl_tcm_error_event_table`, `iwl_rcm_error_event_table`), dump helpers per processor (`iwl_fwrt_dump_lmac_error_log()`, `_umac_`, `_tcm_`, `_rcm_`, `_iml_`, `_fseq_regs()`), and `iwl_fwrt_read_err_table()` for lightweight validity/error-ID probing.
- Dependencies/integration: uses transport memory/PRPH access, device-family gates, PNVM naming (`iwl_pnvm_get_fs_name()`), and assert-description lookup from `img.c`.
- Risks: these structs rely on 32-bit MMIO reads with already-converted endianness, so field layout comments matter; `iwl_fwrt_dump_lmac_error_log()` may reset/reactivate the NIC if it sees a hardware-error sentinel before reading the log, which is a nontrivial side effect.
- Study notes: this file is for console diagnostics, not coredump serialization. The “Do not change this output” comment in the LMAC path signals external tooling depends on exact log text.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/error-dump.h`
- Purpose: shared wire/storage format definitions for legacy and INI firmware dumps.
- Important symbols/configuration: legacy dump type enum `iwl_fw_error_dump_type`, file/TLV structs like `iwl_fw_error_dump_file`, `iwl_fw_error_dump_data`, FIFO/memory/PRPH/paging payload structs, and the newer INI dump family (`iwl_fw_ini_error_dump_data`, `iwl_fw_ini_error_dump_header`, `iwl_fw_ini_error_dump_range`, monitor/error-table/special-memory variants).
- Dependencies/integration: consumed directly by `dbg.c` for size calculations and serialization, and by any parser tooling that reads devcoredump output.
- Risks: many structs are `__packed` and ABI-sensitive; duplicated constants like `MAX_NUM_LMAC` appear here and must stay aligned with runtime/shared-memory logic elsewhere; `iwl_fw_error_next_data()` trusts the serialized `len` field, so malformed dumps would desynchronize parsing.
- Study notes: separate the two formats mentally: legacy dump entries are `type + len + raw payload`; INI dumps wrap regions, ranges, and optional type-specific headers.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/file.h`
- Purpose: core firmware-file ABI header for ucode image layout, TLV types, capability/API bit definitions, debug TLVs, and assorted firmware-side structs.
- Important symbols/configuration: legacy headers (`iwl_ucode_header`), TLV header/types (`iwl_ucode_tlv`, `enum iwl_ucode_tlv_type`), capability/API enums (`iwl_ucode_tlv_api`, `iwl_ucode_tlv_capa`), debug TLVs (`iwl_fw_dbg_*` structs), command-version tables, firmware debug trigger/config TLVs, and helper macros like `iwl_tlv_array_len()`.
- Dependencies/integration: foundational header for `img.h/img.c`, debug dump handling, PNVM parsing, regulatory feature gating, and firmware configuration startup.
- Risks: this is effectively ABI contract space; enum values, packed struct layouts, and bit positions must remain stable; capability sets span multiple 32-bit words and are consumed through bitmaps, so misnumbering a capability would silently alter behavior.
- Study notes: for this subset, the most relevant parts are command-version tables, debug TLVs, PNVM-related TLVs, and capability bits used by `dbg.c`, `pnvm.c`, and `regulatory.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/img.c`
- Purpose: small metadata lookup module for firmware command versions, BIOS revision support, notification versions, and assert-code descriptions.
- Important symbols/configuration: `iwl_fw_lookup_cmd_bios_supported_revision()`, `iwl_fw_lookup_cmd_ver()`, `iwl_fw_lookup_notif_ver()`, static `advanced_lookup[]`, and `iwl_fw_lookup_assert_desc()`.
- Dependencies/integration: all lookups consume `fw->ucode_capa.cmd_versions` / `cmd_bios_tables` populated from firmware TLVs; many other files in this subset use these helpers for versioned parsing or feature selection.
- Risks: lookups are linear scans over firmware-provided tables; defaults are important because “unknown” command/notif versions explicitly fall back to caller-supplied values.
- Study notes: the assert description table only matches on `num & ~FW_SYSASSERT_CPU_MASK`; unmatched codes intentionally collapse to `"ADVANCED_SYSASSERT"`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/img.h`
- Purpose: runtime representation of a loaded firmware image and capability set.
- Important symbols/configuration: `enum iwl_ucode_type`, `struct iwl_ucode_capabilities`, `fw_has_api()`, `fw_has_capa()`, paging constants and `struct iwl_fw_paging`, `struct iwl_fw_dbg`, and the top-level `struct iwl_fw`.
- Dependencies/integration: this is the central data model consumed everywhere in the subset: dump logic reads `fw->dbg`, command/version lookups read `fw->ucode_capa`, paging code reads `fw->img[*].paging_mem_size`, PNVM loading uses embedded `pnvm_data`, and regulatory code reads `ucode_ver`.
- Risks: several arrays and embedded structs mirror firmware ABI or device expectations; capability bitmaps must match the numeric enums in `file.h`; paging-related constants are used in allocation, DMA, and dump paths and must stay coherent.
- Study notes: if following control flow, `struct iwl_fw` is the immutable firmware description, while `struct iwl_fw_runtime` in other headers carries mutable per-device state.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/init.c`
- Purpose: initializes `iwl_fw_runtime`, forwards suspend/resume debug timepoints, and sends a few firmware-configuration commands that depend on runtime/device metadata.
- Important symbols/configuration: `iwl_fw_runtime_init()`, `iwl_fw_runtime_suspend()`, `iwl_fw_runtime_resume()`, `iwl_set_soc_latency()`, and `iwl_configure_rxq()`.
- Dependencies/integration: wires together transport, firmware image, ops hooks, sanitize callbacks, per-dump workers, and debugfs registration; uses command-version lookup to decide low-latency SOC flag behavior and uses transport DMA accessors to build `RFH_QUEUE_CONFIG_CMD`.
- Risks: `iwl_set_soc_latency()` relies on a few `BUILD_BUG_ON()` relationships between transport and firmware flag enums; `iwl_configure_rxq()` allocates a variable-sized command and only applies to family `>= 22000` with multiple RX queues.
- Study notes: this file is the runtime bootstrap glue for the rest of the subset; it does not load firmware, but it prepares the debug/dump machinery and some transport-facing command state.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/notif-wait.c`
- Purpose: generic wait-for-firmware-notification mechanism.
- Important symbols/configuration: `iwl_notification_wait_init()`, `iwl_init_notification_wait()`, `iwl_notification_wait()`, `iwl_wait_notification()`, and `iwl_abort_notification_waits()`.
- Dependencies/integration: uses a spinlocked list of wait entries, a waitqueue, and `struct iwl_rx_packet`; PNVM loading in this subset uses it to block until `PNVM_INIT_COMPLETE_NTFY`.
- Risks: matching supports both WIDE_ID and legacy default-group IDs, which is convenient but easy to misunderstand; wait entries are one-shot and commonly stack-allocated, so callers must follow the init/wait/remove lifetime pattern exactly.
- Study notes: the callback predicate (`fn`) is the extensibility point; notification arrival sets `triggered`, but waking sleepers is separate (`iwl_notification_notify()` inline in the header).

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/notif-wait.h`
- Purpose: public definitions for the notification-wait subsystem.
- Important symbols/configuration: `struct iwl_notif_wait_data`, `struct iwl_notification_wait`, `MAX_NOTIF_CMDS`, and inline helpers `iwl_notification_notify()` / `iwl_notification_wait_notify()`.
- Dependencies/integration: abstracts notification waiting for higher-level firmware flows such as PNVM initialization and any host-command completion paths that use async notifications.
- Risks: the lock annotations (`__acquires`, `__releases`) describe intended lifetime discipline, but actual correctness still depends on callers not reusing entries after removal.
- Study notes: read together with `notif-wait.c`; the header documents the one-shot design and stack-allocation expectation clearly.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/paging.c`
- Purpose: allocates DMA-backed paging buffers, copies paged firmware image sections into them, and informs firmware of paging block addresses.
- Important symbols/configuration: `iwl_free_fw_paging()`, `iwl_init_paging()`, helpers `iwl_alloc_fw_paging_mem()`, `iwl_fill_paging_mem()`, `iwl_send_paging_cmd()`, plus constants from `img.h` such as `PAGING_BLOCK_SIZE`, `NUM_OF_PAGE_PER_GROUP`, and the separator markers.
- Dependencies/integration: consumes `struct fw_img` section layout, runtime paging DB storage, DMA map/unmap primitives, and sends `FW_PAGING_BLOCK_CMD` through the transport.
- Risks: paging assumes a specific firmware section order around `PAGING_SEPARATOR_SECTION`; copy logic uses block-sized increments and validates the last block carefully, so section-length inconsistencies abort and free all paging state.
- Study notes: paging is disabled entirely for `gen2` transports here. The CSS block is treated as paging block 0 and gets a smaller 4K allocation.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/pnvm.c`
- Purpose: selects a PNVM source, parses the PNVM image/TLVs, loads PNVM and reduced-power data into the transport, then waits for firmware PNVM completion notification.
- Important symbols/configuration: source selection enum `iwl_pnvm_source`, parser helpers `iwl_pnvm_parse()` / `iwl_pnvm_handle_section()`, source fetchers `iwl_pnvm_get_from_fs()` and `iwl_get_pnvm_image()`, transport loaders `iwl_pnvm_load_pnvm_to_trans()` / `_load_reduce_power_to_trans()`, and top-level `iwl_pnvm_load()`.
- Dependencies/integration: depends on firmware TLV types from `file.h`, SKU matching, BIOS/UEFI helpers, notification-wait subsystem, and transport hooks for loading PNVM/reduced-power tables.
- Risks: PNVM parsing is stateful and tolerant of multiple container styles, including deprecated separators and embedded TLVs; one failed parse permanently flips `fail_to_parse_pnvm_image`, preventing retries; source selection is family/RF-type sensitive and can silently fall back between BIOS, external file, and embedded data.
- Study notes: the parser searches for a matching SKU block, then for matching HW type within that block, then accumulates payload chunks. The actual “apply” step is transport-owned.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/pnvm.h`
- Purpose: PNVM public API and naming helper.
- Important symbols/configuration: `iwl_pnvm_load()`, timeout constant `MVM_UCODE_PNVM_TIMEOUT`, `MAX_PNVM_NAME`, and inline `iwl_pnvm_get_fs_name()`.
- Dependencies/integration: ties together transport, notification wait state, and firmware metadata; file naming delegates to `iwl_drv_get_fwname_pre()`.
- Risks: file naming is derived mechanically from the firmware prefix, so packaging mismatches show up as missing `.pnvm` files rather than parse failures.
- Study notes: this header is intentionally small because almost all policy lives in `pnvm.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/regulatory.c`
- Purpose: BIOS/UEFI-backed regulatory helper layer for SAR, geographic SAR, PPAG, TAS, DSM-derived settings, and related policy gating.
- Important symbols/configuration: BIOS loader macros (`GET_BIOS_TABLE`, `IWL_BIOS_TABLE_LOADER*`), approved DMI allowlists for PPAG/TAS, SAR helpers (`iwl_sar_geo_support()`, `iwl_sar_geo_fill_table()`, `iwl_sar_fill_profile()`), PPAG/TAS predicates, TAS selection parser, MCC block-list helper, DSM wrapper `iwl_bios_get_dsm()`, and puncturing/RFI predicates.
- Dependencies/integration: bridges runtime state with ACPI/UEFI table readers, firmware version/capability info (`fwrt->fw->ucode_ver`), DMI system identification, and per-platform regulatory data stored in `iwl_fw_runtime`.
- Risks: many decisions are policy-encoded in DMI tables and firmware-version heuristics rather than capability bits; `GET_BIOS_TABLE` prefers UEFI only when `uefi_tables_lock_status` allows it, then falls back to ACPI, so behavior can vary by platform state.
- Study notes: `iwl_sar_geo_support()` is a notable compatibility heuristic based on firmware serial versions because no explicit capability flag exists in the visible code.
