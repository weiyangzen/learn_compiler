## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_core.c`
Purpose: top-level RAS orchestrator for context lifetime, module init/fini ordering, sequence-number FIFO management, timestamp conversion, notifier wrappers, and common GPU/system queries. Important symbols: `ras_core_create/destroy`, `ras_core_sw_init/hw_init`, `ras_core_get_seqno`, `ras_core_event_notify`, `ras_core_convert_soc_pa_to_cur_nps_pages`; depends on `config->sys_fn` plus ACA/UMC/NBIO/GFX/PSP/EEPROM submodules; integration role is the façade every submodule calls back through; risks: `sw_init` returns early on mid-init failure without local cleanup, many wrappers silently degrade to `0`/`false`, and init paths split between firmware EEPROM and direct EEPROM backends.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_core_status.h`
Purpose: shared status-code definitions for the RAS core. Important symbols: `RAS_CORE_NOT_SUPPORTED`, `RAS_CORE_FAIL_*`, `RAS_CORE_GPU_IN_MODE1_RESET`; integration role is cross-module return-code coordination; risk/study note: code often returns these as negative errno-like values (`-RAS_CORE_NOT_SUPPORTED`), so callers must track sign conventions carefully.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cper.c`
Purpose: builds CPER records from `ras_log_info` batches for runtime, fatal, and RMA error reporting. Important symbols: `ras_cper_generate_cper`, `fill_section_hdr`, `fill_section_descriptor`, `cper_generate_runtime_record`, `cper_generate_fatal_record`; depends on `ras_log_ring` data, `ras_core_get_device_system_info`, and CPER layout/types from `ras_cper.h`; risks: assumes every trace in a batch shares `trace_list[0]->event`, unrecognized events only warn, and fatal records are emitted as repeated single-section CPER entries rather than one multi-section record.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cper.h`
Purpose: CPER ABI/layout header defining GUIDs, enums, packed record/section structures, and size/offset helpers. Important symbols: `struct cper_section_hdr`, `struct cper_section_descriptor`, `struct cper_section_runtime`, `struct ras_cper_fatal_record`, `RAS_*_OFFSET`; dependencies are kernel fixed-width types and consumers in `ras_cper.c`; risks: packed structs make this ABI-sensitive, and within the visible subset `RAS_SEC_DESC_LEN`/`RAS_*_SEC_LEN` use undeclared type names (`cper_sec_desc`, `cper_sec_crashdump_*`, `cper_sec_nonstd_err`), so this header is internally inconsistent unless aliases exist elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom.c`
Purpose: direct-I2C EEPROM backend for persisting retired bad-page records in an on-device circular table with checksum and threshold/RMA state. Important symbols: `ras_eeprom_hw_init`, `ras_eeprom_reset_table`, `ras_eeprom_append`, `ras_eeprom_read`, `ras_eeprom_check_storage_status`, `__eeprom_xfer`; depends on `ras_eeprom_sys_func` hooks, GPU reset locking from `ras_core`, and UMC bad-page accounting; integration role is the non-firmware persistence path used by `ras_core_eeprom_recovery` and UMC retirement; risks: public `ras_eeprom_append` rejects `num + ras_num_recs > max` even though lower-level write logic supports wrap/overwrite, write latency is fixed `msleep(10)`, and correctness relies on raw byte-serialized formats rather than `sizeof(struct eeprom_umc_record)`.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom.h`
Purpose: declares EEPROM table versions, threshold policy constants, on-media table/record metadata, and the direct EEPROM control structure/API. Important symbols: `RAS_TABLE_VER_*`, `NONSTOP_OVER_THRESHOLD`, `struct ras_eeprom_table_header`, `struct ras_eeprom_control`, `struct eeprom_umc_record`, `EEPROM_RECORD_SETUP_UMC_ADDR_AND_NPS`; integration role is the schema contract shared by EEPROM, UMC, and higher-level health/status code; study note: only part of `eeprom_umc_record` is serialized, while `cur_nps_*` fields are runtime-only reconstruction helpers.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom_fw.c`
Purpose: firmware-managed bad-page table backend using MP1/SMU messages instead of raw I2C access. Important symbols: `ras_fw_init_feature_flags`, `ras_fw_eeprom_supported`, `ras_fw_get_badpage_count`, `ras_fw_eeprom_read_idx`, `ras_fw_eeprom_update_record`, `ras_fw_eeprom_hw_init`; depends on `ras_mp1.sys_func->mp1_send_eeprom_msg`, UMC IPID parsing, and the same threshold/RMA policy as direct EEPROM; integration role is the alternate persistence path selected by `ras_fw_features`; risks: capacity is hardcoded to `4000`, `ras_fw_get_timestamp` only fetches a 32-bit value into `uint64_t`, and `ras_fw_eeprom_append` only mirrors local counters/bitmaps rather than performing an explicit write itself.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_eeprom_fw.h`
Purpose: firmware-EEPROM control state and function declarations. Important symbols: `struct ras_fw_eeprom_control`, `ras_fw_eeprom_read_idx`, `ras_fw_eeprom_update_record`, `ras_fw_eeprom_check_gpu_status`; integration role is the public contract used by `ras_core`, `ras_umc`, and feature detection; study note: this backend tracks only aggregate record state locally, leaving record storage details behind SMU commands.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx.c`
Purpose: selects GFX RAS helper ops by GC IP version and exposes TA subblock translation. Important symbols: `ras_gfx_hw_init`, `ras_gfx_get_ta_subblock`, `ras_gfx_get_ip_funcs`; depends on `gfx_ras_func_v9_0` and `config->gfx_ip_version`; integration role is narrow: PSP TA error injection asks GFX to translate user-visible subblock IDs into TA-specific indices; risk: `ras_gfx_get_ta_subblock` assumes `gfx->ip_func` is valid after init.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx.h`
Purpose: small interface layer for GFX-specific RAS helpers. Important symbols: `struct ras_gfx_ip_func`, `struct ras_gfx`, `ras_gfx_get_ta_subblock`; integration role is versioned dispatch state stored inside `ras_core_context`; study note: this module exists solely to abstract TA error-injection subblock mapping.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx_v9_0.c`
Purpose: large table-driven mapping for GFX9.x subblocks, including TA subblock numbers and hardware/software-supported error-type masks. Important symbols: `enum ta_gfx_v9_subblock`, `struct ras_gfx_subblock_t`, `ras_gfx_v9_0_subblocks`, `gfx_v9_0_get_ta_subblock`; depends on `enum ras_gfx_v9_subblock` from the header and TA error-type bitmasks; integration role is validation plus translation before PSP TA injection; risks: support masks are encoded positionally in macro arguments, making maintenance error-prone, and sparse/unsupported table entries fail with `-EPERM`.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_gfx_v9_0.h`
Purpose: enumerates all exposed GFX9 subblocks and exports the v9.0 ops table. Important symbols: `enum ras_gfx_v9_subblock`, `gfx_ras_func_v9_0`; integration role is shared index space between callers and the mapping table implementation; study note: enum ordering is effectively part of the injection ABI because `.c` indexes directly into the array by enum value.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_log_ring.c`
Purpose: in-memory batched RAS event log built on a mempool plus radix tree. Important symbols: `ras_log_ring_sw_init/fini`, `ras_log_ring_create_batch_tag`, `ras_log_ring_add_log_event`, `ras_log_ring_get_batch_records`, `ras_rma_aca_reg`; depends on `ras_core_get_utc_second_timestamp`, `ras_core_get_device_system_info`, and radix-tree/mempool primitives; integration role is the source for later CPER export and batched event inspection; risks: under pressure it silently evicts older logs (`ras_log_ring_delete_data`), RMA events synthesize ACA registers rather than reading hardware state, and the mempool minimum is very large (`RAS_LOG_MEMPOOL_SIZE` entries).

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_log_ring.h`
Purpose: log-ring API and data structures for batched error records. Important symbols: `enum ras_log_event`, `struct ras_log_info`, `struct ras_log_batch_tag`, `RAS_LOG_SEQNO_TO_BATCH_IDX`, `MAX_RECORD_PER_BATCH`; integration role is shared schema between log creation, process flow, and CPER generation; study note: `seqno` encodes batch ID in the high bits and sub-sequence in the low 8 bits.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1.c`
Purpose: MP1 abstraction layer selecting bank-query/dump handlers by MP1 IP version and wiring system hooks. Important symbols: `ras_mp1_hw_init`, `ras_mp1_get_bank_count`, `ras_mp1_dump_bank`; depends on `config->mp1_cfg.mp1_sys_fn` and versioned ops such as `mp1_ras_func_v13_0`; integration role is the common entry point for ACA/UMC-style MCA bank discovery; risk: only a small version set is supported and all functionality hard-fails if sys hooks are absent.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1.h`
Purpose: MP1 interface types and public API. Important symbols: `struct ras_mp1_ip_func`, `struct ras_mp1`, `ras_mp1_get_bank_count`, `ras_mp1_dump_bank`; integration role is storing both sys-function and IP-function vtables inside core state; study note: CE and DE bank dumping intentionally share the same abstraction.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1_v13_0.c`
Purpose: MP1 v13 implementation for querying valid MCA bank counts and dumping registers via message IDs. Important symbols: `RAS_MP1_MSG_*`, `mp1_v13_0_get_bank_count`, `mp1_v13_0_dump_bank`, `mp1_ras_func_v13_0`; depends on MP1 sys hooks `mp1_get_valid_bank_count` and `mp1_dump_valid_bank`; integration role is version-specific message selection for CE/DE/UE flows; risk: the `>= MAX_*_BANKS_PER_QUERY` guard rejects counts equal to the named maximum, so the limit is intentionally or accidentally exclusive.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1_v13_0.h`
Purpose: exports the MP1 v13 ops table. Important symbol: `mp1_ras_func_v13_0`; integration role is minimal dispatch glue; study note: all version-specific behavior lives in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio.c`
Purpose: NBIO abstraction for selecting interrupt/memory-partition helpers by NBIO IP version and enabling/disabling related IRQs. Important symbols: `ras_nbio_hw_init/fini`, `ras_nbio_handle_irq_error`, `ras_nbio_get_ip_funcs`; depends on `config->nbio_cfg.nbio_sys_fn` and versioned ops such as `ras_nbio_v7_9`; integration role is the bridge between platform IRQ control and RAS fatal-event handling; risk: the `data` argument is currently unused, so handler context is effectively register-driven only.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio.h`
Purpose: NBIO interface definitions. Important symbols: `struct ras_nbio_ip_func`, `struct ras_nbio`, `get_memory_partition_mode`; integration role is shared dispatch state for IRQ handling and NPS queries; study note: memory-partition mode is surfaced here because UMC address translation depends on it.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio_v7_9.c`
Purpose: NBIO v7.9 register-level handlers for RAS controller interrupts, ATHUB fatal-event interrupts, and memory-partition mode reads. Important symbols: `nbio_v7_9_handle_ras_controller_intr_no_bifring`, `nbio_v7_9_handle_ras_err_event_athub_intr_no_bifring`, `nbio_v7_9_get_memory_partition_mode`, `ras_nbio_v7_9`; depends on SOC15 register access macros and `ras_core_handle_fatal_error`; integration role is the concrete hardware implementation behind generic NBIO callbacks; risks: controller interrupt handling is explicitly `TODO`, and `get_memory_partition_mode` returns `ffs(mem_mode)`, so a zero register yields `0` rather than a valid NPS enum.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio_v7_9.h`
Purpose: exports the NBIO v7.9 ops table. Important symbol: `ras_nbio_v7_9`; integration role is simple version registration; study note: all hardware semantics are encoded in the `.c` register macros.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_process.c`
Purpose: asynchronous RAS event worker managing a FIFO of poison/reset events plus a kthread-driven UMC/non-UMC processing loop. Important symbols: `ras_process_init/fini`, `ras_process_handle_ras_event`, `ras_process_add_interrupt_req`, `ras_process_umc_event`, `ras_process_thread`; depends on `ras_core_event_notify`, `ras_core_update_ecc_info`, `ras_core_query_block_ecc_data`, `ras_umc_log_pending_bad_bank`; integration role is deferred work execution after interrupts or polling wakeups; risks: `kfifo_len(&event_fifo)` is treated like an event count even though the FIFO stores raw bytes, and `kthread_run` failure is checked against `NULL` instead of `IS_ERR`, which is a visible kernel-API misuse.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_process.h`
Purpose: event-request and worker-state declarations for the async processor. Important symbols: `struct ras_event_req`, `struct ras_process`; integration role is the queueable payload schema between interrupt producers and the worker thread; study note: `reset`, `pasid`, and `block` travel together so poison-consumption handling can both notify and request a GPU reset.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp.c`
Purpose: PSP/TA transport layer for loading/unloading the RAS TA, sending runtime TA commands, managing shared GPU memory, and writing PSP ring frames. Important symbols: `ras_psp_load_firmware`, `ras_psp_unload_firmware`, `ras_psp_trigger_error`, `ras_psp_query_address`, `send_psp_cmd`, `send_ras_ta_runtime_cmd`; depends on PSP sys hooks, GPU-memory alloc/free callbacks from `ras_core`, GFX subblock translation, and GPU reset locking; integration role is the secure command path for error injection and address translation; risks: `unload_ras_ta_firmware` unconditionally `kfree`s `ta_ctx->fw_bin.bin_addr` even though load takes a caller-provided pointer, creating an ownership/double-free hazard, and TA command success may be inferred after an ATHUB interrupt even when the returned TA response is intentionally ignored.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp.h`
Purpose: PSP-side state, GPU shared-memory descriptors, TA firmware metadata, and public PSP RAS APIs. Important symbols: `struct gpu_mem_block`, `struct ras_psp_ctx`, `struct ras_ta_ctx`, `struct ras_psp_ta_load`, `struct ras_psp_ta_unload`; integration role is the schema tying together platform allocators, PSP ring transport, and TA session lifecycle; study note: `gpu_mem_block.ref_count` implements local borrowing over externally allocated VRAM buffers.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp_v13_0.c`
Purpose: PSP v13 implementation for reading/writing the RAS ring write pointer. Important symbols: `ras_psp_v13_0_ring_wptr_get`, `ras_psp_v13_0_ring_wptr_set`, `ras_psp_v13_0`; depends on SOC15 MP0 register access; integration role is the hardware-specific piece needed by `send_psp_cmd`; risk/study note: behavior is intentionally tiny, so most PSP complexity is version-independent and lives in `ras_psp.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_psp_v13_0.h`
Purpose: exports the PSP v13 ops table. Important symbol: `ras_psp_v13_0`; integration role is dispatch glue only.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_ta_if.h`
Purpose: host/TA wire-protocol definitions for RAS TA commands, statuses, block/error enums, and shared request/response payloads. Important symbols: `enum ras_ta_cmd_id`, `enum ras_ta_status`, `enum ras_ta_block`, `struct ras_ta_trigger_error_input`, `struct ras_ta_query_address_*`, `struct ras_ta_cmd`; depends on stable field ordering and fixed reserve-pad sizes; integration role is the ABI contract consumed by PSP command marshalling and TA firmware; risk: `RAS_TA_HOST_IF_VER` is fixed at `0`, so version mismatches are fatal and payload size is effectively pinned by the 256-word reserve pads.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc.c`
Purpose: UMC bad-page lifecycle manager covering MCA-to-record conversion, deduplicated logging, pending-bank replay across reset, RAM/ROM bad-page stores, EEPROM sync, and address/bank translation dispatch. Important symbols: `ras_umc_log_bad_bank`, `ras_umc_handle_bad_pages`, `ras_umc_load_bad_pages`, `ras_umc_save_bad_pages`, `ras_umc_translate_soc_pa_and_bank`; depends on UMC IP ops, EEPROM or firmware-EEPROM backends, PSP address query support, and `ras_core_event_notify`; integration role is the core retirement pipeline between ECC discovery and persistent bad-page reservation; risks: dedup keys are page-PFN based and heavily depend on correct NPS reconstruction, and ROM/RAM bad-page arrays are manually resized/copy-managed rather than using higher-level containers.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc.h`
Purpose: UMC constants, address/record structures, IP-function interface, and public UMC RAS APIs. Important symbols: `enum umc_memory_partition_mode`, `struct umc_mca_addr`, `struct umc_phy_addr`, `struct umc_bank_addr`, `struct ras_umc_ip_func`, `struct ras_umc_err_data`; integration role is the schema shared by UMC core logic, EEPROM serialization, and address translation code; study note: `rom_data` tracks persisted records while `ram_data` expands them into retire-able PFN sets for the current NPS mode.

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc_v12_0.c`
Purpose: concrete UMC v12 address-translation and bad-page expansion logic, including MCA-to-PA conversion, NPS-aware row-page derivation, bank-hash reversal, and SOC-PA/bank translation. Important symbols: `umc_v12_0_channel_idx_tbl`, `umc_v12_0_ma2na_mapping`, `lookup_bad_pages_in_a_row`, `umc_v12_0_bank_to_eeprom_record`, `umc_v12_convert_ma_to_pa`, `ras_umc_func_v12_0`; depends on many hardware-specific bit macros from `ras_umc_v12_0.h`, optional PSP TA address queries, and current NPS/VRAM type; integration role is the hardware-specific implementation plugged into generic UMC logic; risks: the algorithm is table/bit-manipulation heavy and only explicitly supports selected NPS modes (`1/2/4/8`), so this is the highest-value file to study when validating retirement correctness.
