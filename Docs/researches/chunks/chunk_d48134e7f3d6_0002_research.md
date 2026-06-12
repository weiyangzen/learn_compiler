# Chunk Research: chunk_d48134e7f3d6_0002

Source: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c`
Line range: 5281-9675

## Scope

This chunk begins in the middle of `CalculatePrefetchSchedule` and ends immediately after the public `dml2_core_calcs_mode_support_ex` wrapper, with the next helper (`CalculatePixelDeliveryTimes`) only introduced by its signature. It covers the tail of prefetch scheduling, global prefetch admission, peak/urgent bandwidth checks, immediate-flip scheduling, watermark and p-state/MALL support calculations, several bandwidth/QoS helpers, and most of the DCN4 mode-support pipeline.

## APIs And Entry Points

- `CalculatePrefetchSchedule(...)` tail, lines 5281-5954: completes prefetch timing/bandwidth calculations and returns `NoTimeToPrefetch`.
- `get_num_lb_source_lines(...)`, lines 5956-5975: computes source lines hidden by line buffer capacity.
- `find_max_impact_plane(...)`, lines 5977-5993: chooses the other plane with maximum return-path impact.
- `calculate_impacted_Tsw(...)`, lines 5995-6005: sums other planes' prefetch swath bytes and divides by bandwidth.
- `CheckGlobalPrefetchAdmissibility(...)`, lines 6007-6119: optional aggregate multi-plane prefetch check under `DML_GLOBAL_PREFETCH_CHECK`.
- `calculate_peak_bandwidth_required(...)`, lines 6121-6338: fills urgent, non-urgent, vactive, and qualifier bandwidth matrices.
- `check_urgent_bandwidth_support(...)`, lines 6340-6414: compares required urgent/vactive bandwidths against available SDP/DRAM bandwidth.
- `get_bandwidth_available_for_immediate_flip(...)`, lines 6416-6440: computes leftover bandwidth for immediate flip.
- `calculate_immediate_flip_bandwidth_support(...)`, lines 6442-6488: validates urgent bandwidth with flip included.
- `CalculateFlipSchedule(...)`, lines 6490-6703: derives per-pipe flip timings and bandwidth.
- `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport(...)`, lines 6705-6980: computes watermarks, active/vblank p-state support, MALL subviewport requirements, and G6 temp-read support.
- `calculate_bytes_to_fetch_required_to_hide_latency(...)`, lines 6982-7023: determines vactive fill bytes needed to hide blackout latency.
- `calculate_vactive_det_fill_latency(...)`, lines 7025-7074: computes informative DET fill delay from excess peak bandwidth.
- `calculate_excess_vactive_bandwidth_required(...)`, lines 7076-7099: derives required excess fill bandwidth from plane override delay.
- `uclk_khz_to_dram_bw_mbps(...)`, lines 7101-7118; `dram_bw_kbps_to_uclk_mhz(...)`, lines 7120-7127: DRAM bandwidth/frequency conversions.
- `get_qos_param_index(...)`, lines 7129-7150; `get_active_min_uclk_dpm_index(...)`, lines 7152-7173: select QoS/DPM table indices for current UCLK.
- `get_pipe_flip_bytes(...)`, lines 7175-7187: estimates flip VM/row/meta bytes.
- `calculate_hostvm_inefficiency_factor(...)`, lines 7189-7216: scales HostVM transfer cost when GPUVM and HostVM are enabled.
- `core_dcn4_g6_temp_read_blackout_table` and `get_g6_temp_read_blackout_us(...)`, lines 7218-7288: table-backed or SoC-overridden G6 blackout lookup.
- `get_max_urgent_latency_us(...)`, lines 7290-7303: computes DCN4x maximum urgent latency.
- `calculate_pstate_keepout_dst_lines(...)`, lines 7305-7325: converts DRAM clock-change watermark to stream destination-line keepout.
- `dml_core_ms_prefetch_check(...)`, lines 7327-7966: mode-support sub-pipeline for extra latency, prefetch, urgent bandwidth, flip, and watermarks.
- `dml_core_mode_support(...)`, lines 7968-9645: main mode-support evaluation.
- `dml2_core_calcs_mode_support_ex(...)`, lines 9647-9665: exported wrapper that calls `dml_core_mode_support` and copies support info on success.

## Control Flow

The tail of `CalculatePrefetchSchedule` finalizes OTO and EQU prefetch paths. It computes rounded VM/row trip times, no-bandwidth latency (`Tno_bw`), swath bytes, OTO bandwidth and time, then derives EQU prefetch time from `VStartup`, setup/calc/wait latency, and scaler delay. If enough time exists, it tries four bandwidth cases (`prefetch_bw1` through `prefetch_bw4`) representing VM+rows+swath, VM+swath, rows+swath, and swath-only pressure. It picks the case whose transfer times match rounded latency constraints, chooses OTO or EQU based on the smaller destination prefetch window, derives VM/row destination-line allocations, prefetch cursor bandwidth, VRatio prefetch values, and per-plane prefetch pixel data bandwidth. Failure clears all prefetch outputs and sets `NoTimeToPrefetch`.

`CheckGlobalPrefetchAdmissibility` models aggregate return-path pressure across planes. For each plane, it estimates detile fill burst bytes, converts that to accumulated return-path cycles, clamps to a ROB/CDB worst case, then computes each plane's `impacted_dst_y_pre` from the most impactful other plane plus remaining planes' prefetch swath time. When the impacted prefetch requirement exceeds the selected per-plane schedule, it requests a one-time prefetch schedule recalculation.

`dml_core_ms_prefetch_check` is a major sub-flow. It computes HostVM inefficiency, 3DLUT settings, extra latency, then enters a do/while that calls `CalculatePrefetchSchedule` for each active plane. After per-plane prefetch, it recomputes deep-sleep DCFCLK, rejects schedules that violate prefetch register limits or VRatio limits, computes prefetch urgent burst factors, calculates peak bandwidth, checks urgent bandwidth, optionally runs global prefetch admission, and repeats if a global-impact recalculation was requested. If prefetch remains supported, it computes available immediate-flip bandwidth, per-pipe flip bytes, lower-bound flip bandwidth, bandwidth-with-flip matrices, and immediate-flip support. It then constructs watermark parameters and calls `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`.

`dml_core_mode_support` is the top-level mode-support pipeline for one minimum clock index. It resets scratch/mode-support state, initializes clocks and bandwidths from `min_clk_table`, validates scaler ratios/taps and source format/rotation, computes bytes-per-pixel/block geometry, vactive swath/cursor/writeback bandwidth, writeback support, viewport and pitch support, DSC/ODM/link choices, DPP/OPP counts, DISPCLK/DPPCLK requirements, output resource counts, DSC/DTBCLK/DSCCLK support, swath/DET allocation, MALL size, VM row/swath geometry, PTE/DCC meta buffers, vactive fill requirements, urgent and trip-to-memory latencies, cursor and vactive burst factors, deep-sleep clock, writeback delay, maximum vstartup, MALL/p-state invalid combinations, outstanding request latency support, mcache settings, available/average bandwidth, prefetch/flip/watermark checks, ROB support, and informative vactive DET fill delay. It finally ANDs all support flags into `ModeSupport`, copies selected programming/support fields, and returns the result.

`dml2_core_calcs_mode_support_ex` is a thin logging wrapper: it calls `dml_core_mode_support`, copies `mode_lib->ms.support` to `out_evaluation_info` only when supported, logs reserved vblank per plane, and returns the boolean result as `unsigned int`.

## State And Data Flow

The chunk uses `mode_lib->scratch` as transient storage and `mode_lib->ms` as the accumulated mode-support state. The main persistent output is `mode_lib->ms.support`, including booleans such as `PrefetchSupported`, `ImmediateFlipSupport`, `ModeSupport`, bandwidth matrices, watermarks, ODM/DSC/FEC/output fields, per-plane DPP and MPC flags, aligned pitches, and MALL/subviewport values.

Important per-plane arrays populated or consumed in this chunk include `NoOfDPP`, `NoOfOPP`, `SwathWidthY/C`, `SwathHeightY/C`, `DETBufferSizeY/C`, `BytePerPixelY/C`, `vactive_sw_bw_l/c`, `cursor_bw`, `RequiredPrefetchPixelDataBWLuma/Chroma`, `RequiredPrefetchBWMax`, `prefetch_vmrow_bw`, `prefetch_cursor_bw`, `VRatioPreY/C`, `LinesForVM`, `LinesForDPTERow`, `dst_y_prefetch`, `final_flip_bw`, `SurfaceSizeInMALL`, `DPTEBytesPerRow`, `meta_row_bytes`, `dpte_row_bw`, `meta_row_bw`, and mcache allocation fields.

The code repeatedly derives stream timing data through `display_cfg->plane_descriptors[k].stream_index`, so per-plane calculations depend on correct plane-to-stream mapping. Phantom pipes are skipped or zeroed in selected checks, but many loops still index by `num_active_planes` and rely on `dml_is_phantom_pipe` branches to avoid counting phantom resources.

## Dependencies

This chunk depends heavily on helpers defined before line 5281, including `dml_is_420`, `dml_is_vertical_rotation`, `CalculateBytePerPixelAndBlockSizes`, `CalculateSinglePipeDPPCLKAndSCLThroughput`, `CalculateSwathAndDETConfiguration`, `CalculateVMRowAndSwath`, `CalculateUrgentLatency`, `CalculateTripToMemory`, `CalculateExtraLatency`, `CalculateUrgentBurstFactor`, `CalculateDCFCLKDeepSleep`, `CalculateDCFCLKDeepSleepTdlut`, `CalculateOutputLink`, `CalculateODMMode`, `CalculateSurfaceSizeInMall`, `calculate_tdlut_setting`, `calculate_bandwidth_available`, `calculate_avg_bandwidth_required`, and `get_urgent_bandwidth_required`.

It also depends on math/log/assert utilities (`math_ceil`, `math_ceil2`, `math_floor2`, `math_max2`, `math_max3`, `math_min2`, `DML_LOG_VERBOSE`, `DML_ASSERT`), compile-time macros (`__DML_VBA_DEBUG__`, `DML_GLOBAL_PREFETCH_CHECK`, `DML_MODE_SUPPORT_USE_DPM_DRAM_BW`), constants (`DML2_MAX_PLANES`, `DML_MAX_CLK_TABLE_SIZE`, `DML_MAX_COMPRESSION_RATIO`, `__DML2_CALCS_MAX_VRATIO_PRE__`, `__DML2_CALCS_MAX_VRATIO_PRE_OTO__`, `__DML2_CALCS_MAX_VRATIO_PRE_EQU__`), and shared structures declared outside the chunk.

## Risks And Edge Cases

- The line range starts mid-`CalculatePrefetchSchedule`, so local variables such as `dcc_mrq_enable`, `Lo`, `vm_bytes`, `tdlut_row_bytes`, and the scratch pointer setup are established in the previous chunk.
- Several divisions assume nonzero timing, bandwidth, and geometry values: `LineTime`, pixel clock, `HTotal`, DCFCLK, SOCCLK, UCLK, FabricClock, available bandwidths, swath widths, bytes per pixel, and row heights. Some branches guard zero bandwidths, but many mode-support formulas rely on upstream validation.
- `find_max_impact_plane` asserts when no other plane is found, then falls back to `this_plane_idx` for `max_idx <= 0`. With plane 0 being the maximum other plane, the `<= 0` condition treats it as invalid and falls back to the current plane, which is surprising and should be cross-checked with intended global prefetch behavior.
- `CalculateFlipSchedule` uses bitwise `&` in boolean tests such as `dcc_mrq_enable & GPUVMEnable`; this works for bool-like inputs but differs from short-circuit `&&`.
- The OTO/EQU prefetch path enforces register-style limits (`dst_y_prefetch < 64`, VM lines `< 32`, row lines `< 16`) after several floating-point roundings. Boundary values near quarter-line increments can flip support decisions.
- `dml_core_ms_prefetch_check` can run the prefetch loop twice when global prefetch impact is enabled; stale per-plane arrays are explicitly reset only for some fields, so cross-iteration state relies on the called helpers overwriting all outputs.
- Several support flags are initialized inside loops or conditionally. For example `DSCSlicesODMModeSupported` is set to true inside the per-plane loop before checks, so a later plane could overwrite a prior failure if not guarded elsewhere.
- `dml_core_mode_support` copies `out_evaluation_info` only on success in the wrapper. Callers expecting failure diagnostics must inspect `mode_lib->ms.support` rather than the output pointer after a failed call.
- There is a visible assignment typo-like pattern in surface setup: `ViewportXStartC` is assigned from `composition.viewport.plane1.y_start` rather than `x_start`. This may be intentional due to rotation conventions, but it is suspicious within this chunk.
- `uclk_khz_to_dram_bw_mbps` with alternate conversion leaves `bw_mbps` at zero if no table entry satisfies `min_uclk_khz >= uclk_khz`, then asserts. Production behavior depends on assertion handling and table sentinel correctness.

## Unresolved Cross-Chunk References

- The beginning of `CalculatePrefetchSchedule` before line 5281 defines its parameters, scratch locals, early dynamic metadata calculations, `TSetup`, `TCalc`, scaler delays, `Tvm_trips`, `Tr0_trips`, `dcc_mrq_enable`, and `Lo` prerequisites.
- The structures used throughout this chunk (`dml2_core_internal_display_mode_lib`, `dml2_core_internal_mode_support`, `dml2_core_calcs_mode_support_locals`, all parameter structs) are declared outside this source range.
- `CalculatePixelDeliveryTimes` begins at the end of the range but its body is outside this chunk, so later mode-programming use of `VRatioPrefetchY/C`, swath widths, and urgent burst outputs is unresolved here.
- The final user-facing consumers of `mode_lib->ms.support`, watermarks, mcache data, DLG/RQ registers, and mode-programming state are outside this range.
- Compile-time behavior for `DML_GLOBAL_PREFETCH_CHECK`, `DML_MODE_SUPPORT_USE_DPM_DRAM_BW`, and `__DML_VBA_DEBUG__` depends on build configuration outside the chunk.
