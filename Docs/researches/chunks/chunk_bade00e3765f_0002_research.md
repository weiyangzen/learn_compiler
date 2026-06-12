# Chunk Research: chunk_bade00e3765f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`
Line range: 5640-9979

## Scope and Role

This chunk covers the central mode-support and mode-programming phase of AMD Display Mode Library 2.0. It starts at the end of `CalculateRequiredDispclk`, defines helper routines for DPPCLK/scaler throughput, MALL/static-screen selection, return bandwidth, DSC delay, bandwidth support, VStartup limits, prefetch parameter marshalling, and VM row/swath parameter marshalling, then implements the full `dml_core_mode_support` and most of `dml_core_mode_programming`.

The visible code is stateful and table-driven: almost every routine reads or writes `struct display_mode_lib_st`, especially `mode_lib->ms` for mode-support state, `mode_lib->mp` for mode-programming/getter-facing state, and `mode_lib->scratch` for large local structs kept off the stack.

The chunk is not a full file view. `dml_core_get_row_heights` begins at line 9941 but continues past line 9979, so only its signature, local declarations, and start of byte/block-size calculation are visible.

## Visible APIs and Entry Points

- `dml_get_return_bw_mbps_vm_only` computes VM-only return bandwidth from SOC bus width, DCFCLK, fabric clock, DRAM speed, VM/HostVM flags, and ideal bandwidth percentages.
- `dml_get_return_bw_mbps` computes general pixel return bandwidth, choosing pixel-only or pixel-and-VM DRAM efficiency depending on `HostVMEnable`.
- `dml_core_mode_support` is the main exported support checker. It populates `mode_lib->ms.support`, chooses MPC combine usage, calculates required clocks, link/DSC constraints, swath/DET/VM row parameters, urgent/prefetch/flip support, watermark-related support, and returns `ModeIsSupported`.
- `dml_core_mode_support_partial` calculates max DET/compressed buffer sizing, applies progressive-to-interlace pixel-clock adjustment, and refreshes `mode_lib->ms.ReturnBW`.
- `dml_core_mode_programming` calculates actual programmed clocks, swath/DET/VM row state, prefetch and immediate-flip schedules, watermarks, DLG/TTU-related timing, DCC configuration, bandwidth summaries, and stutter efficiency for a supported configuration.
- `dml_core_get_row_heights` starts in this chunk as a minimal-input helper for DPTE/META row heights, but its implementation is not visible in full.
- Static helpers visible here include `CalculateSinglePipeDPPCLKAndSCLThroughput`, `CalculateDPPCLK`, `CalculateMALLUseForStaticScreen`, `dml_get_return_dram_bw_mbps`, `DSCDelayRequirement`, `CalculateVActiveBandwithSupport`, `CalculatePrefetchBandwithSupport`, `CalculateBandwidthAvailableForImmediateFlip`, `CalculateImmediateFlipBandwithSupport`, `MicroSecToVertLines`, `CalculateMaxVStartup`, `set_calculate_prefetch_schedule_params`, `dml_prefetch_check`, and `set_vm_row_and_swath_parameters`.

## Core State and Data

- `mode_lib->ms.cache_display_cfg` is the primary input: plane, surface, timing, output, writeback, and hardware configuration arrays are repeatedly indexed by active plane.
- `mode_lib->ms.ip`, `mode_lib->ms.soc`, `mode_lib->ms.state`, `mode_lib->ms.max_state`, and `mode_lib->ms.policy` provide fixed IP limits, bandwidth/latency constants, current power-state clocks, max-state clocks, and policy knobs.
- Support results accumulate in `mode_lib->ms.support`, including scale/taps, source format, viewport size, link capacity, DSC, DPP/pipe availability, clock support, MALL combinations, PTE/DCC metadata buffer limits, prefetch, dynamic metadata, immediate flip, bandwidth, pitch, cursor, writeback, DRAM/FCLK change, USR retraining, and final `ModeSupport[2]`/`ModeIsSupported`.
- The two support-state index `j` represents no-MPC-combine vs MPC-combine-oriented alternatives. Arrays such as `NoOfDPP[j][k]`, `RequiredDPPCLKPerSurface[j][k]`, `SwathWidthYAllStates[j][k]`, `ReturnBWPerState[j]`, and support booleans are calculated for both.
- `mode_lib->mp` stores programming outputs consumed by getter functions: programmed clocks, swath/DET state, VM/PTE/meta row details, prefetch schedule timing, immediate flip data, watermarks, stutter efficiency, DCC block settings, and bandwidth totals.
- `mode_lib->scratch.dml_core_mode_support_locals` and `mode_lib->scratch.dml_core_mode_programming_locals` hold large temporary arrays, dummy outputs, parameter structs, and per-call working values such as `DmlPipe`, SOC parameter copies, VStartup search state, and HostVM inefficiency factors.

## Control Flow

- `dml_core_mode_support` begins by counting active planes, computing max DET/min compressed buffer size, and applying progressive-to-interlace pixel clock adjustment.
- It validates scale ratios/taps, source format and scan restrictions, byte-per-pixel/block sizes, read/write bandwidth, writeback latency, writeback unit count, writeback scale/taps, single-DPP DPPCLK/scaler throughput, line-buffer swath-width limits, and DSC slice defaults.
- It calls `CalculateSwathAndDETConfiguration` once with `ForceSingleDPP = 1` to test single-DPP viewport feasibility, then evaluates MPC combine policy incompatibility.
- For each `j` state, it calculates ODM mode with and without DSC, chooses output link and DSC/FEC requirements, assigns DPP counts, optionally adds MPC combine for bandwidth/unbounded-request policy, calculates DISPCLK/DPPCLK, and checks clock and pipe availability.
- It checks global output constraints: OTG/HDMI-FRL/DP2.0 counts, DSC input BPC, multistream slots, link capacity, P2I with 4:2:0, DSC policy conflicts, link-rate version mismatch, MSO/ODM restrictions, DTBCLK, ODM combine legality, DSCCLK, DSC unit count, and DSC slice count.
- It calculates DSC delays, then recalculates swath/DET for each `j` with actual DPP/ODM decisions, stores per-state swath/DET results, computes surface size in MALL, and calls `CalculateVMRowAndSwath` per state through `set_vm_row_and_swath_parameters`.
- It calculates PTE and DCC meta buffer support, urgent latency/burst factors, projected DCFCLK deep sleep, writeback delays, max VStartup lines, MALL/immediate-flip policy conflicts, optional minimum required DCFCLK, return BW/DRAM BW, ROB support, vertical-active bandwidth support, prefetch support, cursor support, pitch support, and viewport bounds.
- `dml_prefetch_check` is the core support-time prefetch search. For each `j`, it restores per-state swath/DET/DPP state, computes vactive bandwidth support, VM-only BW and HostVM inefficiency, extra latency, then searches prefetch modes and VStartup limits until prefetch, dynamic metadata, VRatio, and immediate flip requirements are satisfied or all options are exhausted.
- Final mode support is the conjunction of dozens of support flags plus policy allowances for max power state assumptions, DRAM/FCLK change support, HostVM/immediate flip constraints, and USR retraining. If either `ModeSupport[0]` or `ModeSupport[1]` is true, it selects `MaximumMPCCombine` based on necessity, policy, and DRAM/FCLK benefit.
- `dml_core_mode_programming` assumes the mode is supported. It resolves DCFCLK/DISPCLK/DPPCLK from required, override, or state frequencies; recomputes byte/block sizes, swath widths, read bandwidth, swath/DET, DCFCLK deep sleep, DSCCLK, DSC delay, MALL sizes, VM row/swath details, HostVM inefficiency, urgent/extra latency, writeback delay, urgent burst factors, and max VStartup limits.
- Programming then performs its own prefetch/VStartup search, incrementing `VStartupLines` through each prefetch mode until prefetch and immediate flip are both acceptable or all modes are tested. A hard assertion triggers after 2500 iterations.
- Once a programming solution is found or exhausted, it computes watermarks and clock-change support, copies watermarks through `memmove`, calculates writeback clock-change end positions, pixel delivery times, meta/PTE times, VM group/request times, MinTTUVBlank, DCC configuration, VStartup adjustment, maximum bandwidth used, and stutter efficiency.

## Dependencies

- This chunk depends on many DML helper routines defined earlier or later in this file or nearby DML code: `RoundToDFSGranularity`, `CalculateMaxDETAndMinCompressedBufferSize`, `PixelClockAdjustmentForProgressiveToInterlaceUnit`, `CalculateBytePerPixelAndBlockSizes`, `CalculateWriteBackDISPCLK`, `CalculateWriteBackDelay`, `CalculateODMMode`, `CalculateOutputLink`, `CalculateSwathAndDETConfiguration`, `CalculateSurfaceSizeInMall`, `CalculateVMRowAndSwath`, `CalculateUrgentLatency`, `CalculateUrgentBurstFactor`, `CalculateDCFCLKDeepSleep`, `UseMinimumDCFCLK`, `CalculatePrefetchMode`, `CalculateTWait`, `CalculatePrefetchSchedule`, `CalculateFlipSchedule`, `CalculateExtraLatency`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `CalculatePixelDeliveryTimes`, `CalculateMetaAndPTETimes`, `CalculateVMGroupAndRequestTimes`, `CalculateDCCConfiguration`, and `CalculateStutterEfficiency`.
- DSC delay depends on `dscceComputeDelay` and `dscComputeDelay`, plus output format, encoder, slice count, ODM mode, and pixel-clock/backend-clock ratio.
- Link checks depend on `RequiredDTBCLK`, `CalculateOutputLink`, output encoder enums, DP rate enums, multistream IDs, lane counts, DSC policy, and forced BPP fields.
- Hardware/policy enums control most branches: ODM mode, MPC combine policy, MALL pstate/static-screen modes, immediate flip requirement, source pixel formats, swizzle modes, rotations, output encoders/formats, DSC modes, DRAM/FCLK support enums, and clock override options.
- The code assumes fixed-size arrays inside `mode_lib->ms`, `mode_lib->mp`, and scratch locals are large enough for `num_active_planes` and that active plane count has already been derived from the cached display configuration.
- Debug and assertion behavior depends on `dml_print`, `dml_print_mode_support`, `ASSERT`, and optional `__DML_VBA_DEBUG__` / `__DML_VBA_ALLOW_DELTA__` compile-time paths.

## Risks and Invariants

- Division-by-zero risk is implicit in many formulas if upstream validation allows zero clocks, ratios, DPP counts, `ReturnBW`, `PixelClockBackEnd`, `HTotal`, or `PixelClock`. The visible code generally assumes valid mode inputs and initialized clock/state data.
- Several helper names use `Bandwith` rather than `Bandwidth`; this is cosmetic but can make symbol searches and API discovery error-prone.
- `CalculateDPPCLK` divides by `DPPPerSurface[k]` and later by `*GlobalDPPCLK`; it relies on at least one active surface and nonzero DPP allocation.
- `CalculateMALLUseForStaticScreen` greedily adds the smallest eligible optimized surface until MALL capacity is exhausted. It assumes enabled surfaces already fit; if explicit enables exceed MALL, the helper does not clear them.
- `DSCDelayRequirement` divides slices differently for ODM 2:1/4:1 and casts slice division through floating constants into `dml_uint_t`; invalid low slice counts can produce zero slices passed to `dscceComputeDelay`.
- The support-time immediate-flip bandwidth call uses `mode_lib->ms.NoOfDPP[j]` with an inline `VBA_ERROR` comment saying `DPPPerSurface` is not assigned at that point. This is an important local invariant for future maintenance.
- The prefetch searches mutate shared per-plane arrays (`PrefetchMode`, `LineTimesForPrefetch`, `VRatioPre*`, required prefetch bandwidths, cursor prefetch BW, flip state). Call ordering is significant because later support checks consume those arrays.
- In `dml_prefetch_check`, the loop condition comment says flip support is acceptable under certain no-HostVM/no-required-iflip cases, but the expression uses `s->ImmediateFlipRequiredFinal || ImmediateFlipSupportedForState[j]`. This deserves cross-checking with surrounding chunks or upstream DML intent.
- `dml_core_mode_support` has long all-conditions-must-pass expressions. Adding a new support flag requires ensuring it is initialized for both `j` states and included in the final conjunction if it should be fatal.
- Pitch support compares computed aligned pitches against supplied pitches. Any change in block-size or macro-tile helpers can silently flip mode support outcomes.
- `dml_core_mode_programming` contains a 2500-iteration assert in the prefetch search. Bad policy bounds or VStartup progression can turn unsupported modes into assertion failures rather than graceful failure in debug/assert builds.
- `memmove` is intentionally used for watermarks because source and destination can alias. Replacing it with `memcpy` is explicitly unsafe according to the in-code comment.
- In the writeback bandwidth summary, `s->WRBandwidth` is not reset inside the per-plane loop before checking each plane. If a disabled writeback plane follows an enabled one, the previous value appears to carry into `TotalWRBandwidth`; this may be intentional only if all active planes have writeback state normalized elsewhere, but it is a visible risk.
- `dml_core_get_row_heights` is cut off mid-body, so invariants for its output pointers and row-height math cannot be verified in this chunk.

## Unresolved Cross-Chunk References

- Lines before 5640 contain the start of `CalculateRequiredDispclk` and many helper implementations called here. Their assumptions about clock granularity, output links, swath/DET, VM rows, urgent latency, watermarks, and stutter efficiency are required to fully validate this chunk.
- `dml_core_get_row_heights` continues after line 9979. The visible portion only shows local setup and the start of `CalculateBytePerPixelAndBlockSizes`.
- The definitions of `display_mode_lib_st`, mode-support/programming local structs, parameter structs, enums, and array bounds are outside this chunk.
- The getter functions that consume `mode_lib->mp` outputs are outside this range, so the precise external contract for each programming field is unresolved here.
- The meaning of state index `j` is inferred from comments and assignments in this chunk; any broader policy around `MaximumMPCCombine` and hardware programming of DPP/ODM/DSC fields should be checked in adjacent chunks.
- The support-time prefetch/flip condition and MALL pstate/static-screen policy restrictions should be compared with earlier/later DML versions or comments outside this chunk to determine whether the visible boolean logic exactly matches intended behavior.
