# Chunk Research: chunk_56ee67a593c5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c`
Line range: 1-6840

## Scope

This chunk contains the top and main body of the DCN 3.14 Display Mode Library VBA implementation. It starts with includes, constants, the local `Pipe` aggregate, and forward declarations, then defines most of the file's mode validation and recalculation pipeline. The chunk ends inside `CalculateSwathAndDETConfiguration`, so that helper is not syntactically complete in this range.

The code is explicitly marked as "gcc-parsable HW gospel" and intentionally does not follow normal Linux kernel style. Most functions operate on `struct display_mode_lib *mode_lib` by reading and mutating the embedded `mode_lib->vba` state block.

## APIs And Data Defined

- Local constants and types:
  - `BPP_INVALID`, `BPP_BLENDED_PIPE`, `DCN314_MAX_DSC_IMAGE_WIDTH`, `DCN314_MAX_FMT_420_BUFFER_WIDTH`, `__DML_VBA_MIN_VSTARTUP__`, `__DML_ARB_TO_RET_DELAY__`, and `__DML_MIN_DCFCLK_FACTOR__`.
  - `typedef struct Pipe`, a compact per-plane snapshot used when calling the prefetch scheduler.
- Public or externally visible functions in this chunk:
  - `dml314_recalculate(struct display_mode_lib *mode_lib)`: calls mode support, progressive-to-interlace pixel-clock adjustment, display pipe configuration, then final clock/prefetch/watermark/performance calculations.
  - `dml314_CalculateWriteBackDISPCLK(...)`: computes required writeback DISPCLK from pixel clock, ratios, taps, line buffer, source width, destination width, and `HTotal`.
  - `dml314_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)`: the large validation and state-selection engine for DCN 3.14.
- Static helpers fully visible in this chunk include:
  - DSC delay helpers: `dscceComputeDelay`, `dscComputeDelay`.
  - Clock and scheduling helpers: `CalculatePrefetchSchedule`, `RoundToDFSGranularityUp`, `RoundToDFSGranularityDown`, `CalculateTWait`, `CalculateVupdateAndDynamicMetadataParameters`, `CalculateFlipSchedule`, `CalculatePrefetchSchedulePerPlane`, `CalculateMaxVStartup` declaration only.
  - Surface, VM, bandwidth, and buffering helpers: `CalculateBytePerPixelAnd256BBlockSizes`, `CalculateDCCConfiguration`, `CalculatePrefetchSourceLines`, `CalculateVMAndRowBytes`, `CalculateRowBandwidth`, `CalculateWatermarksAndDRAMSpeedChangeSupport`, `CalculateDCFCLKDeepSleep`, `CalculateUrgentBurstFactor`, `CalculatePixelDeliveryTimes`, `CalculateMetaAndPTETimes`, `CalculateVMGroupAndRequestTimes`, `CalculateStutterEfficiency`.
  - Link/output helper: `TruncToValidBPP`.
  - Display pipe helper: `DisplayPipeConfiguration`.
- Static helpers only partially visible or declared here:
  - `CalculateSwathAndDETConfiguration` begins at line 6728 and continues beyond line 6840.
  - Prototypes reference later definitions outside the chunk for `CalculateSwathWidth`, `CalculateExtraLatency`, `CalculateExtraLatencyBytes`, `CalculateUrgentLatency`, `UseMinimumDCFCLK`, `CalculateUnboundedRequestAndCompressedBufferSize`, `UnboundedRequest`, and `CalculateMaxVStartup`.

## Control Flow

- `dml314_recalculate` is the compact top-level recalculation path. It depends on earlier-populated `mode_lib->vba` inputs, runs validation/configuration via external `ModeSupportAndSystemConfiguration`, applies `PixelClockAdjustmentForProgressiveToInterlaceUnit`, configures per-pipe DET/swath allocation with `DisplayPipeConfiguration`, then computes clocks, prefetch schedule, watermarks, urgent behavior, and stutter efficiency in `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation`.
- `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation` is a post-selection calculation pass for the chosen voltage/MPC state. It:
  - Recomputes `ReturnBW` for the selected state.
  - Calculates writeback DISPCLK, luma/chroma scaler throughput, DPPCLK, DISPCLK, DSCCLK, DSC delay, swath width, read bandwidth, and DCFCLK deep sleep.
  - Computes VM/PTE/meta row bytes and prefetch source lines per plane.
  - Iterates `VStartupLines` from `__DML_VBA_MIN_VSTARTUP__` until prefetch and immediate flip are supported or the maximum startup limit is exceeded.
  - Computes urgent burst factors, immediate flip schedule, unbounded request/compressed buffer settings, watermarks, delivery times, VM group times, minimum TTU in vblank, DCC block configuration, final vstartup adjustment, total read bandwidth, and stutter efficiency.
- `dml314_ModeSupportAndSystemConfigurationFull` performs broad validation across SoC voltage states and two MPC-combine candidates. Its major phases are:
  - Basic capability checks for scaler ratios/taps, source format/scan/tiling, writeback latency/units/ratios/taps, cursor support, pitch alignment, viewport bounds, FMT buffer limits, DSC input constraints, DSC unit count, ODM 4:1 constraints, link capacity, ROB capacity, vertical active bandwidth, PTE buffer size, prefetch, dynamic metadata, and immediate flip.
  - Per-plane byte/block-size calculation, initial read/write bandwidth, maximum swath constraints, and single-DPP viewport support.
  - Per-state/per-MPC assignment of ODM combine, MPC combine, DPP count, required DPPCLK/DISPCLK, total active DPP, total pipes, and projected DCFCLK deep sleep.
  - Link BPP selection through `TruncToValidBPP` for DP/eDP/HDMI paths, including DSC fallback where allowed.
  - Per-state DSC delay, swath/DET, VM/PTE/meta row, urgent latency, urgent burst, return bandwidth, ROB, and prefetch/immediate-flip calculations.
  - Final `ModeSupport[i][j]` and `ValidationStatus[i]` assignment, then selection of `VoltageLevel`, `ModeIsSupported`, `ImmediateFlipSupport`, `MPCCombineEnable[]`, `DPPPerPlane[]`, `DCFCLK`, `DRAMSpeed`, `FabricClock`, `SOCCLK`, `ReturnBW`, and `maxMpcComb`.
- `CalculatePrefetchSchedule` is a dense per-pipe scheduler. It computes vupdate/dynamic metadata timing, scaler-to-output timing, VM and row fetch windows, prefetch bandwidth candidates, destination lines for VM/row/pixel-data prefetch, prefetch luma/chroma ratios, required prefetch pixel data bandwidth, and error flags. It returns `true` on schedule failure and clears output bandwidth/line fields when it detects an error.
- `CalculateVMAndRowBytes` computes DCC meta row bytes, meta PTE bytes, DPDE bytes, pixel PTE request geometry, PTE buffer fit, VM group bytes, DPTE group bytes, and returns total PDE/meta-PTE bytes. It has separate linear/tiled and horizontal/vertical scan paths, and scales VM/PTE bytes for HostVM dynamic levels.
- `CalculateWatermarksAndDRAMSpeedChangeSupport` computes urgent, DRAM clock change, writeback, stutter, and Z8 watermarks, then classifies DRAM clock change support as vactive, vblank, or unsupported based on active margins, synchronized vblank, and prefetch mode.
- `CalculateStutterEfficiency` computes compressed read bandwidth, zero-size request contribution, effective compressed buffer size, critical DET buffering period, burst time, and final stutter/Z8 efficiencies.
- `CalculateSwathAndDETConfiguration` is only partially visible. In the visible portion it calls `CalculateSwathWidth`, sets `*ViewportSizeSupport = true`, then starts a per-plane loop to derive minimum swath heights from source pixel format, tiling, and scan direction. The branch for `dm_420_8 && dm_vert` is cut at line 6840 before the function assigns DET sizes or final viewport support flags.

## State And Data Effects

- The chunk heavily mutates `mode_lib->vba`. Important written state includes:
  - Clock state: `DISPCLK`, `DISPCLK_calculated`, `DPPCLK[]`, `DPPCLK_calculated[]`, `GlobalDPPCLK`, `DSCCLK_calculated[]`, `DCFCLK`, `DCFCLKState[][]`, `DCFCLKDeepSleep`, `ProjectedDCFCLKDeepSleep[][]`, `SOCCLK`, `FabricClock`, `DRAMSpeed`, and `ReturnBW`.
  - Plane configuration: `DPPPerPlane[]`, `MPCCombineEnable[]`, `ODMCombineEnablePerState[][]`, `NoOfDPP[][][]`, swath widths/heights, DET buffer split, byte-per-pixel values, 256-byte block geometry, and viewport-size support flags.
  - Validation state: `ModeSupport[][]`, `ModeIsSupported`, `ValidationStatus[]`, `ScaleRatioAndTapsSupport`, `SourceFormatPixelAndScanSupport`, `WritebackLatencySupport`, `WritebackScaleRatioAndTapsSupport`, `CursorSupport`, `PitchSupport`, `LinkCapacitySupport[]`, `ROBSupport[][]`, `PrefetchSupported[][]`, `DynamicMetadataSupported[][]`, `VRatioInPrefetchSupported[][]`, and immediate flip support flags.
  - Memory scheduling state: `PDEAndMetaPTEBytesFrame[]`, `PixelPTEBytesPerRow[]`, `MetaRowByte[]`, row bandwidth arrays, `DestinationLinesForPrefetch[]`, VM/row line counts, prefetch bandwidths, prefetch ratios, urgent burst factors, `final_flip_bw[]`, and VM/meta/PTE timing arrays.
  - Watermark and power-state state: `UrgentWatermark`, `DRAMClockChangeWatermark`, writeback watermarks, stutter and Z8 watermarks, stutter efficiency metrics, `MinTTUVBlank[]`, `AllowDRAMClockChangeDuringVBlank[]`, and `AllowDRAMSelfRefreshDuringVBlank[]`.
- Most static helpers communicate through output pointer arguments and array parameters. Many of those output pointers point directly into `vba_vars_st` arrays.
- Several helpers intentionally ignore parameters using `(void)` casts, preserving VBA-style signatures while avoiding compiler warnings.
- Debug and diagnostic side effects are via `dml_print`, `DTRACE`, and `ASSERT`. Some `dml_print` calls are not guarded by `__DML_VBA_DEBUG__`, so this code can emit diagnostic messages on scheduling failures or some calculation paths.

## Dependencies

- Local includes provide almost all types, enums, macros, and helper math:
  - `dc.h`
  - `../display_mode_lib.h`
  - `display_mode_vba_314.h`
  - `../dml_inline_defs.h`
- The code depends on `struct display_mode_lib`, `struct vba_vars_st`, `mode_lib->vba.soc`, `mode_lib->vba.ip`, and many enum families such as `source_format_class`, `dm_swizzle_mode`, `scan_direction_class`, `output_format_class`, `output_encoder_class`, `odm_combine_mode`, `clock_change_support`, `unbounded_requesting_policy`, and validation status enums.
- It depends on DML math/helper macros and functions including `dml_min`, `dml_max`, `dml_max3`, `dml_max4`, `dml_max5`, `dml_ceil`, `dml_floor`, `dml_round`, `dml_log2`, `ASSERT`, `DTRACE`, and `dml_print`.
- It calls functions not defined in this chunk:
  - `ModeSupportAndSystemConfiguration`
  - `PixelClockAdjustmentForProgressiveToInterlaceUnit`
  - `CalculateMinAndMaxPrefetchMode`
  - `CalculateSwathWidth`
  - `CalculateExtraLatency`
  - `CalculateUrgentLatency`
  - `UseMinimumDCFCLK`
  - `CalculateUnboundedRequestAndCompressedBufferSize`
  - `UnboundedRequest`
  - `CalculateMaxVStartup`
- Array bounds depend on constants such as `DC__NUM_DPP__MAX` and `DC__NUM_CURSOR__MAX`, which are declared outside this source chunk.

## Risks And Invariants

- This code is formula-heavy hardware model code. Small changes to arithmetic, rounding direction, enum comparisons, or branch ordering can change mode validation outcomes, selected voltage level, clocks, watermarks, and support flags.
- Many calculations divide by inputs that are expected to be nonzero, such as `PixelClock`, `DPPCLK`, `DISPCLK`, `DCFCLKDeepSleep`, `ReturnBW`, `WritebackLatency`, `VRatio`, `SwathWidth`, block heights, PTE request sizes, and line times. Only a few paths explicitly guard zero, for example the early return in `CalculatePrefetchSchedule` when `DPPCLK` or `DISPCLK` is zero.
- The code assumes `NumberOfActivePlanes`, `soc.num_states`, cursor counts, and related dimensions fit the fixed-size `vba_vars_st` arrays. There are no local bounds checks around most loops.
- `dml314_ModeSupportAndSystemConfigurationFull` contains loops of the form `for (i = v->soc.num_states; i >= 0; i--)` and accesses arrays by `i`. This appears intentional for this VBA model but is sensitive to array sizing and signed loop behavior.
- Several support booleans are cumulative across nested loops. If a variable such as `NoChroma` or `FMTBufferExceeded` is not reset at the expected scope, later states can inherit earlier findings. The visible code relies on this behavior.
- Prefetch scheduling uses multiple fallback bandwidth candidates and error paths. When any error is detected, the function zeros several outputs; callers must treat those zeroed values as invalid and not as valid low-bandwidth requirements.
- `CalculateFlipSchedule` computes `final_flip_bw` by dividing by destination line counts; it relies on earlier branches producing nonzero line counts when GPUVM or DCC work exists.
- `CalculateWatermarksAndDRAMSpeedChangeSupport` and `CalculateStutterEfficiency` use aggregate bandwidth/compression values that can become zero if invoked with unusual no-plane or zero-bandwidth inputs. Normal callers appear to assume at least one active plane with valid bandwidth.
- The chunk boundary is inside a compound condition in `CalculateSwathAndDETConfiguration`. Any chunk-level parser or summarizer must not treat lines 6728-6840 as a complete function.

## Unresolved Cross-Chunk References

- The rest of `CalculateSwathAndDETConfiguration` is outside this chunk. The visible prefix does not show final rounded swath-byte calculations, DET luma/chroma split assignment, or per-plane viewport support writes.
- `CalculateSwathWidth` is declared and called in this chunk but defined after line 6840. Its exact swath width, maximum swath height, and upper-bound rounding rules are required to fully understand `DisplayPipeConfiguration`, `dml314_ModeSupportAndSystemConfigurationFull`, and the partial `CalculateSwathAndDETConfiguration` body.
- `CalculateExtraLatency`, `CalculateExtraLatencyBytes`, `CalculateUrgentLatency`, `UseMinimumDCFCLK`, `CalculateUnboundedRequestAndCompressedBufferSize`, `UnboundedRequest`, and `CalculateMaxVStartup` are referenced but defined later. Their formulas directly affect prefetch support, DCFCLK selection, unbounded request selection, urgent latency, and maximum startup limits.
- `ModeSupportAndSystemConfiguration` and `PixelClockAdjustmentForProgressiveToInterlaceUnit` are called by `dml314_recalculate` but are not defined in this file range; they determine the state entering the visible recalculation pass.
- The declarations of `struct vba_vars_st`, all enum values, array sizes, and SoC/IP parameter layouts are in included headers or other source chunks.
- Tests or callers that validate these formulas, expected mode-support decisions, and hardware-specific constants are outside this chunk.
