# Chunk Research: chunk_3aa69e53188f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c`
Line range: 9676-13402

## Scope

This chunk covers the tail of `CalculatePixelDeliveryTimes`, all of the local timing helpers that feed DLG/TTU programming, the large `dml_core_mode_programming` mode-programming pipeline, and the exported getter layer at the end of the file. The central state object is `mode_lib->mp`, a `struct dml2_core_internal_mode_program`, which is zeroed and rebuilt by mode programming and then consumed by the watermarks, pipe register, stream programming, FAMS2, mcache/MALL, support-info, and informative getters.

## APIs and Entry Points

- `dml2_core_calcs_mode_programming_ex(...)` is the public wrapper for `dml_core_mode_programming(...)`. It takes `struct dml2_core_calcs_mode_programming_ex`, runs the full programming pass, logs the boolean result, and returns `mode_lib->mp.PrefetchAndImmediateFlipSupported`.
- `dml2_core_calcs_get_dpte_row_height(...)` is a utility API that derives block sizes with `CalculateBytePerPixelAndBlockSizes`, seeds `mode_lib->scratch.calculate_vm_and_row_bytes_params`, calls `CalculateVMAndRowBytes`, and returns only the requested DPTE row height.
- `dml2_core_calcs_cursor_dlg_reg(...)` fills cursor DLG register fields, mainly `dst_x_offset`, fixed QoS levels, and ramp controls.
- `dml2_core_calcs_get_watermarks(...)`, `dml2_core_calcs_get_arb_params(...)`, and `dml2_core_calcs_get_pipe_regs(...)` expose DCHUBBUB watermark, ARB, RQ, DLG, TTU, and DET register programming derived from `mode_lib->mp`.
- `dml2_core_calcs_get_global_sync_programming(...)` and `dml2_core_calcs_get_stream_programming(...)` export vready/vstartup/vupdate/pstate-keepout programming for a pipe.
- `dml2_core_calcs_get_global_fams2_programming(...)` and `dml2_core_calcs_get_stream_fams2_programming(...)` translate core/meta state into DMUB FAMS2 global and per-stream command structures.
- `dml2_core_calcs_get_mcache_allocation(...)`, `dml2_core_calcs_get_mall_allocation(...)`, `dml2_core_calcs_get_plane_support_info(...)`, `dml2_core_calcs_get_stream_support_info(...)`, and `dml2_core_calcs_get_informative(...)` expose computed allocation, support, and diagnostic data.

Internal helpers introduced or completed in this chunk are `CalculateMetaAndPTETimes`, `CalculateVMGroupAndRequestTimes`, `CalculateStutterEfficiency`, `is_dual_plane`, `dml_get_plane_idx`, `rq_dlg_get_wm_regs`, `log_and_substract_if_non_zero`, `rq_dlg_get_rq_reg`, `rq_dlg_get_dlg_reg`, and `rq_dlg_get_arb_params`.

## Control Flow

- Lines 9676-9769 complete `CalculatePixelDeliveryTimes`. For each active surface it calculates luma/chroma line delivery times in active and prefetch phases. If vertical ratio is `<= 1`, timing is based on swath width, DPP count, horizontal ratio, and pixel clock; otherwise it is based on scaler throughput and DPPCLK. A second loop converts line times into request times by dividing by requests-per-swath.
- Lines 9771-9967 calculate metadata, PTE, and TDLUT group timing. The helper first derives nominal destination lines per PTE/meta row, then calculates meta chunk timing only when DCC and MRQ are enabled, then calculates PTE group timing only when GPUVM is enabled.
- Lines 9969-10111 calculate VM group/request delivery timing for vblank and flip. It counts lower-level VM groups and requests from DPDE0 bytes, DCC meta PTE bytes, and optional TDLUT PTE bytes, then divides destination-line budgets by those counts and halves times for more than two GPUVM page-table levels.
- Lines 10113-10400 calculate stutter and Z8 stutter efficiency. It aggregates compressed and zero-size bandwidth, estimates effective compressed-buffer capacity, picks the critical non-phantom surface by smallest DET buffering time, computes stutter burst time, suppresses stutter efficiency when writeback is active, adjusts with vblank only when timings are synchronized/single-OTG, and sets `DCHUBBUB_ARB_CSTATE_MAX_CAP_MODE`.
- Lines 10402-12076 implement `dml_core_mode_programming`. The pipeline initializes scratch and `mode_lib->mp`, maps pipes to planes, imports clocks from `programming`, resolves ODM/DPP/DSC state, computes byte/block/swath/DET configuration, computes MALL and VM row/swath attributes, computes mcache and bandwidth availability, computes TDLUT and latency terms, evaluates prefetch schedule, evaluates urgent and flip bandwidth, and only when prefetch/flip support succeeds performs DCC configuration, watermarks, delivery times, VM/meta/PTE timings, vstartup adjustments, writeback bandwidth, stutter efficiency, and final DCFCLK deep sleep hysteresis.
- Lines 12078-13402 are mostly accessors/converters from internal calculation state to externally consumed programming or informative structures. They do not recompute mode support except for `dml2_core_calcs_get_dpte_row_height`; they expect `mode_lib->mp` and `mode_lib->ms` to have already been populated by earlier support/programming passes.

## State and Data Dependencies

- `dml_core_mode_programming` consumes `in_display_cfg`, `min_clk_table`, `cfg_support_info`, and `programming`, and mutates `mode_lib->scratch` and `mode_lib->mp`.
- It depends heavily on helpers defined earlier in the file: swath/DET, byte/block, DCC, DSC, MALL, VM-row, mcache, bandwidth, urgent latency, prefetch, flip, watermark, pstate keepout, and QoS conversion helpers.
- Major input structures are `struct dml2_display_cfg`, `struct core_display_cfg_support_info`, `struct dml2_mcg_min_clock_table`, `struct dml2_core_internal_display_mode_lib`, and `struct dml2_display_cfg_programming`.
- Major output state arrays in `mode_lib->mp` include clocks, ODM mode, DPP count, swath dimensions, DET allocation, request sizes, VM/PTE/meta row sizes, prefetch schedule, urgent burst factors, bandwidth requirements/availability, watermarks, DCC programming, stutter efficiency, delivery times, vstartup/vupdate/vready timing, mcache/MALL allocations, and ARB/DLG/RQ register source values.
- Getter functions depend on generated static `dml_get_*` accessors defined earlier through macros, plus `mode_lib->mp.pipe_plane` for pipe-to-plane translation.

## Dependencies

- Math and utility dependencies include `math_ceil2`, `math_floor2`, `math_min2`, `math_max2`, `math_max3`, `math_pow`, `math_log2_approx`, `memset`, and `DML_ASSERT`.
- Display-format and topology dependencies include `dml_is_vertical_rotation`, `dml_is_phantom_pipe`, `dml_get_num_active_pipes`, `dml_calc_pipe_plane_mapping`, `dml_is_420`, `is_dual_plane`, source format enums, swizzle mode enums, ODM mode enums, pstate method enums, and FAMS2 DMUB structures.
- Hardware-programming dependencies include DCHUB reference clock selection, DLG fixed-point register scaling, DCHUBBUB watermark fields, RQ chunk/group size encodings, DET segment sizing, ARB outstanding request/rate-limit settings, and FAMS2 stream/global command formats.
- Compile-time debug paths are guarded by `__DML_VBA_DEBUG__`; best-case Z8 stutter recomputation is guarded by `__DML_VBA_ALLOW_DELTA__`.

## Risks and Edge Cases

- `CalculatePixelDeliveryTimes` divides by `pixel_clock_mhz`, horizontal ratios, scaler throughputs, `Dppclk`, and request-per-swath arrays without local zero checks. The caller relies on prior support validation and assertions.
- `CalculateMetaAndPTETimes` computes meta chunk thresholds as unsigned arithmetic. If `2 * min_meta_chunk_width` is smaller than a meta request dimension, the threshold underflows and can change chunk-count decisions.
- `CalculateVMGroupAndRequestTimes` declares `num_group_per_lower_vm_stage` and `num_req_per_lower_vm_stage` outside the surface loop and accumulates them across planes before writing per-plane outputs. That may be intentional global VM sharing, but it is a cross-plane coupling that should be verified against the DML formula. In the same helper, chroma DPDE0 request accounting adds `dpde0_bytes_per_frame_ub_c[k]` without `/ 64`, unlike luma, and the TDLUT group `math_ceil2(tdlut_pte_bytes_per_frame[k] / vm_group_bytes[k], 1)` performs integer division before the ceil.
- `CalculateStutterEfficiency` assumes nonzero total compressed/data bandwidth. All-phantom or zero-bandwidth configurations would risk divide-by-zero. It also indexes `stream_descriptors[k]` while checking writeback inside a loop over planes, although most surrounding code uses each plane's `stream_index`.
- Several chroma start-x assignments appear to use `plane1.y_start` where an x coordinate is expected in the mode-programming setup for VM row/mcache parameters. This may be a copy/paste typo unless the struct has unusual semantics.
- `dml_core_mode_programming` mutates shared scratch parameter structs without always clearing every field immediately before reuse. Most fields are assigned explicitly, but stale fields are a risk when helper structs evolve.
- `rq_dlg_get_rq_reg` divides `stored_swath_l_bytes / stored_swath_c_bytes` for dual-plane DET split selection. Dual-plane formats normally have chroma bytes, but the helper does not guard zero stored chroma size locally.
- `rq_dlg_get_dlg_reg` clamps some register-sized fields but asserts others. In production builds where assertions are disabled, out-of-range values may pass through for fields that are only asserted. Also, the clamp warning paths for `dst_y_per_pte_row_nom_*` update local variables after assigning register fields, so the register field itself may not be clamped as intended.
- `dml2_core_calcs_get_stream_support_info` comments say phantom vblank is the max of phantom requirement and main vblank, but the code caps it to `main_v_blank_lines`, effectively taking a minimum when the phantom requirement is larger.
- `dml2_core_calcs_get_informative` derives per-plane `PrefetchMode[k]` from `out->display_config.plane_descriptors->overrides` without indexing by `k`, so every plane appears to use plane 0's reserved-vblank override.

## Unresolved Cross-Chunk References

- The start of `CalculatePixelDeliveryTimes` is before line 9676, so the full function signature and first inputs are only partially visible in this chunk.
- Most calculation helpers called by `dml_core_mode_programming` are defined earlier in the same source file and need earlier chunks for formula-level validation.
- The definitions of `struct dml2_core_internal_mode_program`, scratch locals, parameter structs, and exported register/programming structs are in headers outside this chunk.
- The mode-support pass that populates `mode_lib->ms` is outside this range, but the informative and support getters read both `mode_lib->ms` and `mode_lib->mp`.
- The callers that decide ordering between support calculation, mode programming, and getter invocation are outside this chunk.
- Hardware register field widths, FAMS2 command semantics, and the intended global-vs-per-plane VM group accounting require external programming guides or adjacent DML implementations for confirmation.
