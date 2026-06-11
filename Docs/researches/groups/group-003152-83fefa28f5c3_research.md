## `sources/bpf-next/drivers/s390/block/dasd_eckd.c`

Purpose: main ECKD DASD discipline/driver for s390 CKD devices. It binds the `ccw_driver` to known control-unit/device IDs, populates the `dasd_discipline`, probes/configures hardware, builds CCW/TCW programs, handles format/layout detection, path management, alias/PAV behavior, ESE/extent-pool logic, HPF/zHPF transport mode, PPRC/copy-pair logic, and ioctl-style control operations.

Important symbols/configuration:
- Device discovery/registration: `dasd_eckd_ids`, `dasd_eckd_driver`, `dasd_eckd_discipline`, `dasd_eckd_init`, `dasd_eckd_cleanup`.
- Layout/math helpers: `recs_per_track`, `set_ch_t`, `dasd_eckd_cdl_special`, `dasd_eckd_cdl_reclen`.
- Request builders: `define_extent`, `locate_record`, `locate_record_ext`, `prefix_LRE`, `prepare_itcw`, `dasd_eckd_build_cp*`, `dasd_eckd_build_format`, `dasd_eckd_build_check*`.
- Device characterization/startup: `dasd_eckd_read_conf`, `dasd_eckd_read_features`, `dasd_eckd_read_vol_info`, `dasd_eckd_read_ext_pool_info`, `dasd_eckd_check_characteristics`, `dasd_eckd_do_analysis`.
- Path/alias/PAV handling: `dasd_eckd_pe_handler`, `dasd_eckd_path_available_action`, `dasd_eckd_reload_device`, `dasd_eckd_reset_ccw_to_base_io`.
- ESE/extent pool: `dasd_eckd_is_ese`, `dasd_eckd_space_*`, `dasd_eckd_ext_pool_*`, `dasd_eckd_ese_format`, `dasd_eckd_ese_read`.
- Service/control: reserve/release/SNID/Symm IO ioctls, `dasd_eckd_check_attention`, `dasd_eckd_handle_cuir`, `dasd_eckd_handle_oos`, `dasd_eckd_query_pprc_status`, `dasd_eckd_copy_pair_swap`.
- Hardware capability gates come from feature bytes (`private->features.feature[...]`), `fcx_max_data`, control-unit types, and globals like `dasd_nofcx`, `dasd_nopav`, `dasd_page_cache`.

Dependencies:
- Internal DASD core via `dasd_int.h`: request alloc/free/sleep helpers, generic probe/online/offline/path handling, block objects, path masks, copy relations, ERP hooks.
- s390 channel I/O and transport-mode infrastructure: `ccw_device_*`, `css_*`, `itcw`, `tcw`, `tidaw`, `idal_*`, sense parsing, channel path descriptors.
- `dasd_eckd.h` wire-format structs and command constants.

Integration role:
- This is the full protocol implementation behind ECKD block I/O on s390. The `dasd_discipline` vtable connects it to the generic DASD core, while the `ccw_driver` connects it to the kernel’s channel subsystem. Almost every ECKD-specific behavior funnels through this file.

Risks:
- Very high protocol density: many command encodings, feature-bit branches, and device-type special cases are embedded as literal values.
- Concurrency is nontrivial: workqueues, path mask mutation, alias reassignment, copy-pair swaps, and fallback global preallocated requests all interact with device locks and reference counts.
- ABI/hardware correctness is fragile: sense-byte parsing, EBCDIC identifiers, packed command payloads, and DMA/IDAW/TIDAW construction must exactly match hardware expectations.
- Error-handling paths are subtle: `-EAGAIN` sometimes means “retry later because clock/XRC/path state changed”, while other errors trigger ERP, device reload, or path disablement.

Study notes:
- Read startup in this order: `dasd_eckd_probe` -> `dasd_eckd_check_characteristics` -> `dasd_eckd_do_analysis`.
- For data path study three builders separately: single-record CCW, command-mode track I/O, transport-mode track I/O.
- ESE support is layered on top of normal I/O by interpreting sense data and issuing formatting/zero-fill/release-space follow-ups, not by a separate discipline.

## `sources/bpf-next/drivers/s390/block/dasd_eckd.h`

Purpose: hardware/protocol header for ECKD DASD. It defines CCW opcodes, PSF/DSO suborders, response codes, attention message formats, geometry/configuration structures, feature/result payloads, extent-pool data, alias/PAV bookkeeping types, and the private per-device state layout.

Important symbols/configuration:
- CCW opcodes such as `DASD_ECKD_CCW_DEFINE_EXTENT`, `...LOCATE_RECORD[_EXT]`, `...READ/WRITE[_MT/_CKD/_KD]`, `...PFX`, `...RCD`, `...DSO`.
- Control constants: `FCX_MAX_DATA_FACTOR`, `DASD_ECKD_RCD_DATA_SIZE`, `DASD_ECKD_MAX_BLOCKS`, `DASD_ECKD_RAS_EXTS_MAX`, CUIR/OOS message codes.
- Wire-format structs: `DE_eckd_data`, `LO_eckd_data`, `LRE_eckd_data`, `PFX_eckd_data`, `eckd_count`, `ch_t`, `chr_t`.
- Device/config query layouts: `dasd_eckd_characteristics`, `dasd_ned`, `dasd_sneq`, `vd_sneq`, `dasd_gneq`, `dasd_rssd_*`, `dasd_psf_*`, `dasd_dso_ras_*`.
- Alias/PAV state: `alias_root`, `alias_server`, `alias_lcu`, `alias_pav_group`, `dasd_conf`, `dasd_conf_data`, `dasd_eckd_private`.

Dependencies:
- Consumed directly by `dasd_eckd.c` and `dasd_eer.c`.
- Relies on Linux/s390 integer types and the broader DASD core types declared elsewhere (`dasd_device`, `dasd_ccw_req`, `attrib_data_t`, `dasd_uid`).

Integration role:
- This header is the ECKD binary contract. The packed structs are what gets DMA’d to and from the storage subsystem, and `dasd_eckd_private` is the discipline-local state shared across probing, path events, and I/O construction.

Risks:
- Bitfields plus `__packed` are ABI-critical and architecture-sensitive; any layout drift would break device commands.
- Many fields are hardware-defined but sparsely self-describing, so wrong interpretation of a single bit can misconfigure permissions, timestamps, path handling, or extent operations.
- The large private struct mixes protocol state, topology state, feature caches, and counters, so invariants depend on disciplined initialization/clearing in the .c file.

Study notes:
- Keep this header open when reading `dasd_eckd.c`; most of the driver logic is just populating these structures.
- Focus first on `DE_eckd_data`, `LO_eckd_data`, `LRE_eckd_data`, `PFX_eckd_data`, and `dasd_eckd_private`; they explain most runtime behavior.

## `sources/bpf-next/drivers/s390/block/dasd_eer.c`

Purpose: misc character device for extended error reporting (EER) from ECKD DASD devices. It exposes a per-open ring buffer that receives opaque event records written by the DASD driver when fatal errors, PPRC events, no-path/out-of-space situations, or state changes occur.

Important symbols/configuration:
- Module parameter `eer_pages` controls per-reader buffer size in pages.
- Per-reader state: `struct eerbuffer` with page-backed ring buffer, `head/tail`, and `residual` tracking for partial reads.
- Ring-buffer primitives: `dasd_eer_get_free_bytes`, `dasd_eer_get_filled_bytes`, `dasd_eer_start_record`, `dasd_eer_write_buffer`, `dasd_eer_read_buffer`.
- Exported producer API: `dasd_eer_write`, `dasd_eer_snss`, `dasd_eer_enable`, `dasd_eer_disable`.
- Trigger encoders: `dasd_eer_write_standard_trigger`, `dasd_eer_write_snss_trigger`.
- Userspace interface: `dasd_eer_open`, `dasd_eer_read`, `dasd_eer_poll`, `dasd_eer_close`, `dasd_eer_fops`, misc device `dasd_eer`.

Dependencies:
- Depends on `dasd_int.h` for `dasd_device`, `dasd_ccw_req`, queueing, and flags.
- Uses ECKD opcode `DASD_ECKD_CCW_SNSS` and `DASD_ECKD_MAGIC` from `dasd_eckd.h`.
- Integrates with block/device lifecycle via `device->eer_cqr` and DASD device flags.

Integration role:
- This is an optional observability path. The ECKD driver can enable one preallocated SNSS request per device, and then push error/state-change records into every open reader’s private buffer.

Risks:
- Record eviction is destructive: if a reader is mid-record and the writer overwrites old data, `residual` becomes `-1` and the next read fails with `-EIO`.
- The buffer stores opaque blobs with only a length prefix and `"EOR"` trailer; compatibility depends on consumers understanding the exact trigger payload layout.
- Locking is split between a spinlock for buffer state and a mutex for the shared userspace staging buffer; partial-read behavior is correct but subtle.

Study notes:
- Read the buffer code first; the error-reporting logic is straightforward once the record format is clear.
- `dasd_eer_snss` is the only asynchronous trigger path; other trigger types write immediately from already-available state.

## `sources/bpf-next/drivers/s390/block/dasd_erp.c`

Purpose: generic DASD error-recovery-program support. It allocates/free ERP requests from device-local memory pools, provides the default retry action and chain unwinding, and centralizes sense logging hooks.

Important symbols/configuration:
- Allocation lifecycle: `dasd_alloc_erp_request`, `dasd_free_erp_request`.
- Default recovery policy: `dasd_default_erp_action` retries until `cqr->retries` is exhausted, refreshing `lpm` unless the request is path-verification-only.
- Default post-processing: `dasd_default_erp_postaction` frees chained ERP requests and maps overall ERP success/failure back onto the original request.
- Logging helpers: `dasd_log_sense`, `dasd_log_sense_dbf`.

Dependencies:
- Uses `dasd_int.h` core types and device chunk allocators.
- Defers protocol-specific sense dumping to the active discipline via `device->discipline->dump_sense[_dbf]`.

Integration role:
- This file is discipline-agnostic infrastructure. ECKD and FBA plug these helpers into their `erp_action`/`erp_postaction` hooks, and device-specific ERP code can chain requests around this base behavior.

Risks:
- Hard `BUG_ON` size limits assume ERP command/data payloads fit within one page each.
- ERP chain ownership is strict: `refers`/`function` must be valid, and list removal/free ordering must match producer expectations.
- The default action is intentionally simple; devices needing richer recovery must override it correctly or they will just retry/fail.

Study notes:
- Treat this as lifecycle glue rather than hardware logic.
- The key mental model is “ERP requests wrap an original CQR via `refers`, then `postaction` collapses the chain back down.”

## `sources/bpf-next/drivers/s390/block/dasd_fba.c`

Purpose: FBA DASD discipline for fixed-block-architecture devices. It is much smaller than ECKD: probe/read characteristics, compute geometry, build normal READ/WRITE/DEFINE-EXTENT/LOCATE CCW chains, support discard/write-zeroes, and provide minimal ERP/device-change handling.

Important symbols/configuration:
- Driver/discipline registration: `dasd_fba_ids`, `dasd_fba_driver`, `dasd_fba_discipline`, `dasd_fba_init`, `dasd_fba_cleanup`.
- Protocol helpers: local `define_extent`, `locate_record`, FBA opcodes `DASD_FBA_CCW_*`.
- Startup: `dasd_fba_check_characteristics`, `dasd_fba_do_analysis`, `dasd_fba_fill_geometry`.
- I/O builders: `dasd_fba_build_cp_regular`, `dasd_fba_build_cp_discard`, `dasd_fba_build_cp`.
- Discard helper logic: `ccw_write_no_data`, `ccw_write_zero`, `count_ccws`.
- Teardown/logging: `dasd_fba_free_cp`, `dasd_fba_dump_sense`, `dasd_fba_dump_sense_dbf`.

Dependencies:
- Depends on `dasd_int.h` for the generic DASD core and on `dasd_fba.h` for FBA wire-format structs.
- Uses block-layer request iteration, IDAL helpers, channel I/O APIs, and the generic DASD probe/online/path code.

Integration role:
- Provides the alternate DASD discipline for FBA hardware. It plugs into the same generic DASD framework as ECKD but skips the alias/path/feature complexity and always allocates a block device.

Risks:
- Discard support encodes a z/VM-specific alignment workaround: unaligned ends are explicitly zero-written while aligned middle ranges use “write with no data payload” semantics. That behavior is easy to misunderstand.
- Like ECKD, the request builders manually assemble DMA/IDAW-backed channel programs, so buffer alignment and segment sizing are correctness-critical.
- ERP behavior is minimal; most failures just reuse the default retry logic.

Study notes:
- Start with `dasd_fba_build_cp_regular`; it is the clearest example of how the DASD core expects a discipline to translate requests into CCWs.
- `has_discard = true` is meaningful here because discard is implemented as protocol behavior, not just block-layer advertisement.

## `sources/bpf-next/drivers/s390/block/dasd_fba.h`

Purpose: FBA protocol/header definitions. It describes the wire-format payloads for FBA define-extent and locate-record commands plus the device-characteristics block read during probe.

Important symbols/configuration:
- `DASD_FBA_MAX_BLOCKS` caps chained block count.
- Wire-format structs: `DE_fba_data`, `LO_fba_data`, `dasd_fba_characteristics`.
- `dasd_fba_characteristics.mode.bits.data_chain` is particularly important because `dasd_fba.c` branches on it to decide whether the device can chain data without reissuing locate-record commands.

Dependencies:
- Used directly by `dasd_fba.c`; depends only on basic kernel integer types.

Integration role:
- This is the FBA-side hardware ABI description. The .c file mostly fills these packed structures and interprets the returned characteristics to choose request-building strategy.

Risks:
- Like the ECKD header, this is protocol-facing packed data; field layout is part of the device contract.
- The bitfield-heavy `mode`/`features` unions are compact but easy to misuse if future code assumes ordinary C layout instead of hardware-defined semantics.

Study notes:
- `DE_fba_data` and `LO_fba_data` are enough to understand most of `dasd_fba.c`.
- Compare this header with `dasd_eckd.h` to see how much simpler FBA’s command model is than ECKD’s.
