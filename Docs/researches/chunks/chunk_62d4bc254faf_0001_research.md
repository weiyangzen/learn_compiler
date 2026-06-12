# Chunk Research: chunk_62d4bc254faf_0001

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`
Line range: 1-5639

## Scope

This chunk covers the opening half of AMD DC DML 2.0 display mode core. It includes file headers, local constants, a large block of static helper declarations, and helper implementations through `CalculateRequiredDispclk`. The public file-level entry points (`dml_core_mode_support`, `dml_core_mode_programming`, getters, and wrapper APIs) are outside this chunk, so this report describes the calculation primitives visible here and their likely role in later mode validation/programming.

## APIs and Helper Groups

- File setup: includes `display_mode_core.h`, `display_mode_util.h`, `display_mode_lib_defines.h`, and `dml_assert.h`; defines local constants `DML2_MAX_FMT_420_BUFFER_WIDTH`, `TB_BORROWED_MAX`, and `DML_MAX_VSTARTUP_START`.
- Declarations at lines 40-838 expose this chunk's internal calculation surface. Most functions are `static`, use DML scalar aliases (`dml_uint_t`, `dml_float_t`, `dml_bool_t`), and return results via output pointers or arrays.
- DSC/output helpers:
  - `dscceComputeDelay` calculates DSC compression engine pixel delay from bpc, bpp, slice width/count, output format, and encoder class.
  - `dscComputeDelay` adds fixed DSCC pipeline delay by output pixel format.
  - `TruncToValidBPP` clamps or rejects requested link bpp against HDMI/DP/DP2 bandwidth, DSC limits, ODM mode effects, audio slots, and link lane/rate capacity.
  - `CalculateOutputLink` selects HDMI, DP/eDP HBR/HBR2/HBR3, or DP2 UHBR10/UHBR13.5/UHBR20 behavior, toggles DSC/FEC when required or "if necessary", and emits `OutBpp`, type/rate enums, and required DP slots.
  - `RequiredDTBCLK` estimates DTBCLK for compressed or uncompressed output, including audio tributary blanking overhead in DSC mode.
- Prefetch and scheduling helpers:
  - `CalculateTWait` maps prefetch mode, MALL p-state policy, DRR synchronization, DRAM/FCLK latency, urgent latency, and self-refresh latency to the wait time used before prefetch.
  - `CalculatePrefetchMode` turns the user policy enum into a min/max prefetch mode search range.
  - `CalculateVUpdateAndDynamicMetadataParameters` calculates vupdate/vready pixel offsets plus dynamic metadata timing (`TSetup`, `Tdmbf`, `Tdmec`, `Tdmsks`).
  - `CalculatePrefetchSchedule` is the largest helper in this chunk. It computes scaler/output delay, dynamic metadata feasibility, VM/PTE and row request timing, destination prefetch lines, prefetch pixel bandwidth, luma/chroma prefetch ratios, and prefetch VM/row bandwidth. It returns a boolean error flag and zeroes many outputs when the schedule is invalid.
  - `CalculatePrefetchSourceLines` derives prefetch source line count, `VInitPreFill`, and max swaths from scaling ratio, taps, interlace mode, rotation, viewport motion, and swath geometry.
  - `CalculateFlipSchedule` estimates immediate flip VM/row request timing and bandwidth, then marks per-pipe immediate flip support based on destination-line register limits and minimum row time.
- Surface layout and request helpers:
  - `CalculateBytePerPixelAndBlockSizes` maps source format and swizzle/tiling to luma/chroma bytes-per-pixel, DET bytes-per-pixel, 256-byte block dimensions, and macro-tile dimensions.
  - `CalculateDCCConfiguration` derives DCC max uncompressed/compressed/independent block sizes by luma/chroma, accounting for DET capacity, 420/RGBE-alpha behavior, request direction, scan direction assumptions, and whether DCC is enabled.
  - `CalculateVMAndRowBytes` computes metadata row bytes, meta PTE bytes, DPDE bytes, PTE request dimensions/sizes, dpte row heights/widths, one-row-per-frame alternatives, and returns total PDE/meta PTE bytes for a plane component.
  - `CalculateRowBandwidth` converts metadata/PTE row byte counts and row heights into row bandwidth for luma/chroma.
  - `CalculateVMGroupAndRequestTimes` turns VM group sizes and DPDE/meta-PTE frame bytes into per-group and per-request timings for vblank and immediate flip.
  - `CalculateMetaAndPTETimes` computes nominal/vblank/flip chunk times for DCC metadata and GPUVM PTE groups, including separate luma/chroma handling and one-row-per-frame behavior.
  - `CalculateVMRowAndSwath` orchestrates VM group byte selection, luma/chroma `CalculateVMAndRowBytes` calls, MALL static-screen decisions, PTE buffer mode, one-row-per-frame fallback, DCC meta buffer checks, host-VM scaling of row bytes, and row bandwidth outputs.
- Bandwidth, latency, and watermark helpers:
  - `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport` computes urgent, USR, DRAM/FCLK, writeback, stutter, and Z8 watermarks, evaluates active latency hiding per surface, determines USR/FCLK/DRAM clock-change support, and estimates subviewport MALL lines.
  - `CalculateDCFCLKDeepSleep` estimates deep-sleep DCFCLK from delivery times, bandwidth, return bus width, DPP allocation, and scaler throughput.
  - `CalculateUrgentBurstFactor` and `CalculatePixelDeliveryTimes` calculate per-surface burst factors and line/request delivery times for luma, chroma, cursor, nominal, and prefetch paths.
  - `CalculateExtraLatency`, `CalculateHostVMDynamicLevels`, `CalculateExtraLatencyBytes`, and `CalculateUrgentLatency` model additional latency from return path, chunking, DCC metadata, GPUVM/HostVM dynamic levels, and optional fabric-clock adjustment.
  - `UseMinimumDCFCLK` evaluates two DPP states and computes minimum DCFCLK state values for average and peak prefetch bandwidth, including VM, DPTE, metadata, dynamic metadata, and urgent latency constraints.
- Swath, DET, MALL, and stutter helpers:
  - `CalculateSwathWidth` derives single-DPP and per-pipe swath widths, upper-bound swath widths, and maximum swath heights from viewport, rotation, DPP count, ODM mode, block sizes, and surface bounds.
  - `CalculateSwathAndDETConfiguration` chooses swath heights and DET split/allocation behavior from source format, tiling, swath widths, DET size, DCC, and plane geometry.
  - `CalculateSurfaceSizeInMall` estimates static-screen MALL footprint including pixel and DCC metadata regions and reports whether enabled static surfaces exceed allocated MALL.
  - `CalculateDETBufferSize` allocates DET buffer per surface from total return-buffer resources, supporting unbounded-request special handling, explicit overrides, per-surface minimums, DPP scaling, and bandwidth-proportional remainder assignment.
  - `CalculateMaxDETAndMinCompressedBufferSize` derives max total DET, nominal per-DPP DET, and minimum compressed buffer size from return-buffer configuration, with optional nominal DET override.
  - `CalculateMALLUseForStaticScreen` is declared in this chunk but its implementation begins after the requested range.
  - `CalculateStutterEfficiency` estimates compressed-buffer effectiveness, critical-surface stutter period, burst time, stutter/Z8 efficiencies, burst counts, and best-case variants while excluding phantom pipes and writeback-limited cases.
- Clock and pipe helpers:
  - `RoundToDFSGranularity` rounds clocks up/down to DFS granularity based on VCO speed.
  - `CalculateWriteBackDISPCLK` and `CalculateWriteBackDelay` compute writeback clock and delay constraints.
  - `PixelClockAdjustmentForProgressiveToInterlaceUnit` doubles front-end pixel clock for interlaced timings when the progressive-to-interlace OPP unit is supported, preserving backend pixel clock.
  - `CalculateODMMode` chooses bypass/combine/split/MSO ODM mode and DPP count from output format/encoder, DSC, available pipes, current state DISPCLK, max DISPCLK, slice constraints, and ODM policy.
  - `CalculateRequiredDispclk` starts at the end of this chunk and computes required DISPCLK from ODM-adjusted pixel clock, downspread, ramping margin, DFS rounding, and max DISPCLK. Its final return logic continues beyond line 5639.

## Control Flow

The chunk is organized as declarations first, then static helper implementations. There is no top-level mode-support loop in this range, but the visible helpers form a pipeline used by later entry points:

1. Format/tiling setup calculates bytes-per-pixel, block sizes, macro-tile dimensions, DCC request sizes, swath widths/heights, and DET/MALL footprints.
2. VM and row calculations derive metadata/PTE bytes, row heights, request widths, PTE grouping, row bandwidth, one-row-per-frame alternatives, and buffer feasibility.
3. Clock and output calculations choose ODM mode, required DISPCLK/writeback clocks, link bpp/rate/DSC/FEC, and DTBCLK requirements.
4. Timing calculations produce vupdate/dynamic metadata timing, prefetch schedules, immediate flip schedules, delivery times, meta/PTE times, and VM group/request times.
5. Bandwidth/latency calculations feed watermarks, DRAM/FCLK/USR support, DCFCLK deep sleep, urgent burst factors, extra latency, and stutter efficiency.

Most helpers are deterministic calculators with local temporaries and output-pointer side effects. Several orchestrators (`CalculatePrefetchSchedule`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `CalculateVMRowAndSwath`, `CalculateDETBufferSize`, `UseMinimumDCFCLK`) combine per-plane loops with shared aggregate totals, so their results depend on both individual surface parameters and global active-surface state.

## State and Data Mutation

- The file does not define persistent global mutable state in this chunk. Constants and debug prints are the only file-scope items visible.
- Many helpers use `struct display_mode_lib_scratch_st` to avoid large stack frames. Visible scratch substructures include `CalculatePrefetchSchedule_locals`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport_locals`, `CalculateVMRowAndSwath_locals`, and `UseMinimumDCFCLK_locals`.
- Parameter structs such as `CalculatePrefetchSchedule_params_st`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport_params_st`, `CalculateVMRowAndSwath_params_st`, and `UseMinimumDCFCLK_params_st` carry large arrays and output pointers. These are defined in headers outside this chunk.
- Per-surface arrays are mutated heavily: row sizes, swath widths, DET sizes, PTE buffer modes, MALL use flags, bandwidths, delivery times, clock-change support, and link properties are all written by helper calls.
- Error signaling is mixed. Some helpers return invalid sentinel values such as `__DML_DPP_INVALID__`; some return `dml_bool_t`; many set `*Support` or `*NotExceeded` flags; several also zero related outputs after detecting invalid schedules.
- Debug and diagnostic output uses `dml_print`, sometimes outside `#ifdef __DML_VBA_DEBUG__`, so these helpers can have logging side effects depending on how `dml_print` is configured.

## Dependencies

- Header-defined types, enums, constants, and structs are central dependencies: source/output formats, swizzle modes, ODM policies/modes, MALL policies, DML plane count constants, display configuration structs, parameter structs, and scratch structs.
- Math utilities from `display_mode_util.h` are used throughout: `dml_min`, `dml_max`, `dml_max3`, `dml_max4`, `dml_floor`, `dml_ceil`, `dml_round`, `dml_log2`, and rotation helper `dml_is_vertical_rotation`.
- Assertions and diagnostics depend on `ASSERT` and `dml_print`.
- `dml_get_num_active_planes` is called by `PixelClockAdjustmentForProgressiveToInterlaceUnit` and is defined outside this chunk.
- Later chunks are expected to call these helpers from whole-mode support/programming logic and to provide implementations for declared helpers whose bodies are outside or partly outside this line range.

## Risks and Edge Cases

- Division-by-zero risk is visible in many formulas if caller-provided clocks, line totals, byte-per-pixel values, swath sizes, bandwidths, row heights, or group counts are zero. A few checks exist (`Dppclk == 0 || Dispclk == 0`, `ASSERT(*PixelPTEReqWidth)`, bandwidth greater-than-zero cases), but most helpers assume validated inputs.
- Several calculations cast floating-point results to unsigned integers after floor/ceil/round. Boundary behavior can materially change support decisions, DET allocation, PTE row heights, DP slots, and prefetch timing.
- Some formulas subtract unsigned-like values before division or rounding. Underflow or negative intermediate behavior is possible when surfaces are very small, compressed-buffer reservations exceed available space, or page/table byte estimates are below fixed offsets.
- `CalculatePrefetchSchedule` has dense interdependent timing equations and resets outputs to zero on `MyError`. Callers must treat the returned boolean and zeroed outputs consistently or later bandwidth checks can be misleading.
- `CalculateDETBufferSize` allocates shared DET resources through a multi-pass heuristic. Explicit overrides and phantom-pipe handling can consume or skip pool space in ways that later buffer checks must validate.
- `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport` uses synchronized-surface inference from blending/timing, DRR, and synchronized timings. Incorrect `BlendingAndTiming` or timing arrays can change whether DRAM/FCLK changes are considered vactive, vblank, DRR-vblank, or unsupported.
- Link selection in `CalculateOutputLink` mutates `RequiresDSC` after failed uncompressed attempts when DSC is optional. Consumers must not assume DSC state is fixed solely by the input `DSCEnable`.
- The chunk contains comments marking `VBA_DELTA` and `VBA_ERROR`, indicating intentional divergence from or known issues in the VBA model. These are compatibility-risk hotspots for future changes.
- Some diagnostic `dml_print` calls are unconditional in performance-sensitive helpers. If enabled in production-like paths, they may add noise or overhead.

## Unresolved Cross-Chunk References

- `CalculateRequiredDispclk` is cut off by this chunk boundary; its final max/ramping selection and return behavior must be read in the next chunk.
- Declarations for `CalculateSinglePipeDPPCLKAndSCLThroughput`, `CalculateDPPCLK`, `CalculateMALLUseForStaticScreen`, `DSCDelayRequirement`, `CalculateVActiveBandwithSupport`, `CalculatePrefetchBandwithSupport`, `CalculateBandwidthAvailableForImmediateFlip`, and `CalculateImmediateFlipBandwithSupport` appear before line 839, but their bodies are outside or mostly outside this chunk.
- The main mode-support and programming entry points that orchestrate these helpers are later in the file, so call order, retry loops over states/prefetch modes, and final acceptance criteria are unresolved here.
- Parameter struct definitions, scratch struct layouts, enum values, and constants such as `__DML_MAX_VRATIO_PRE_OTO__`, `__DML_NUM_PLANES__`, `__DML_ARB_TO_RET_DELAY__`, and `__DML_DPP_INVALID__` are defined in headers outside the chunk.
- The behavior of `dml_print`, `ASSERT`, and math helpers is external. Their exact rounding/assert/logging semantics matter for numerical parity and error handling.
