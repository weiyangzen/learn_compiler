# Research: sources/bpf-next/drivers/s390/block/dasd_eckd.c

Source group: `group-003152-83fefa28f5c3`
Grouped report: `Docs/researches/groups/group-003152-83fefa28f5c3_research.md`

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
