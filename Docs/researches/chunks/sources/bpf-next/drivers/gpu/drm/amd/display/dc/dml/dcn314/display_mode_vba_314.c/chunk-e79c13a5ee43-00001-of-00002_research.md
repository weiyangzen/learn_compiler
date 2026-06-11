## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn314/display_mode_vba_314.c`

Partial-view note for chunk `00001-of-00002` only. This file is the DCN3.14 DML/VBA solver: it computes mode support, pipe topology, clocks, prefetch timing, VM/DCC overhead, watermarks, immediate-flip support, and stutter efficiency for AMD display pipelines. The top-level entrypoints visible here are `dml314_recalculate()` for the active chosen state and `dml314_ModeSupportAndSystemConfigurationFull()` for exhaustive per-state validation.

Important symbols and configuration:
- `Pipe`: local per-plane snapshot passed into timing helpers; bundles clocks, scaling ratios, format, scan mode, cursor count, DCC, ODM, and block geometry.
- Constants/macros: `DCN314_MAX_DSC_IMAGE_WIDTH`, `DCN314_MAX_FMT_420_BUFFER_WIDTH`, `__DML_VBA_MIN_VSTARTUP__`, `__DML_ARB_TO_RET_DELAY__`, `__DML_MIN_DCFCLK_FACTOR__`; these strongly shape DSC limits, FMT buffering limits, vstartup search, reorder timing, and minimum deep-sleep DCFCLK.
- Core calculators:
  - DSC: `dscceComputeDelay()`, `dscComputeDelay()`
  - Prefetch: `CalculatePrefetchSchedule()`, `CalculatePrefetchSourceLines()`, `CalculateTWait()`
  - VM/DCC: `CalculateVMAndRowBytes()`, `CalculateDCCConfiguration()`, `CalculateRowBandwidth()`
  - Clocking: `RoundToDFSGranularityUp/Down()`, `CalculateDCFCLKDeepSleep()`, `dml314_CalculateWriteBackDISPCLK()`
  - Watermarks/stutter/flip: `CalculateWatermarksAndDRAMSpeedChangeSupport()`, `CalculateFlipSchedule()`, `CalculateStutterEfficiency()`
  - Pipe geometry: `CalculateBytePerPixelAnd256BBlockSizes()`, `CalculateSwathWidth()`/`CalculateSwathAndDETConfiguration()` (the latter is cut off in this chunk).
- State carrier: almost everything writes into `mode_lib->vba` (`struct vba_vars_st`), using large per-plane/per-state arrays like `RequiredDPPCLK`, `PDEAndMetaPTEBytesPerFrame`, `PrefetchModePerState`, `ModeSupport`, `ValidationStatus`.

Dependencies and integration role:
- Depends on `dc.h`, `display_mode_lib.h`, `display_mode_vba_314.h`, and `dml_inline_defs.h` for enums, SOC/IP limits, helper math (`dml_min/max/ceil/floor/log2/round`), assertions, tracing, and the `display_mode_lib`/`vba` data model.
- Integrates as the hardware-derived policy engine for DRM/DC validation. It translates source timing/format/output choices into required DISPCLK/DPPCLK/DCFCLK, determines ODM/MPC split strategy, checks DSC/link feasibility, and produces watermarks/support flags used by higher-level mode validation and programming.
- The “full” path iterates all SOC states and MPC/ODM combinations, then selects `VoltageLevel`, `DPPPerPlane`, `DCFCLK`, `ReturnBW`, and `ImmediateFlipSupport` for the winning configuration.

Risks and sharp edges visible in this chunk:
- Extremely stateful: many helpers mutate shared `vba` arrays, so call ordering matters and refactors are risky.
- Heavy use of magic constants and hardware formulas with minimal abstraction; correctness is tied to undocumented hardware assumptions.
- Partial debug gating: many `dml_print()` calls are unconditional, not only under `__DML_VBA_DEBUG__`.
- Duplicate macro definitions for `BPP_INVALID` and `BPP_BLENDED_PIPE` appear twice.
- Multiple loops use `for (i = v->soc.num_states; i >= 0; i--)`; if backing arrays are sized to `num_states`, that pattern is worth checking carefully.
- Validation is multi-constraint and nonlocal: a small change in prefetch, VM sizing, or ODM policy can cascade into different selected clocks/state.
- The chunk ends mid-function (`CalculateSwathAndDETConfiguration`), so final swath/DET rules are incomplete here.

Study notes:
- Read this file as a pipeline of derived-state phases:
  1. format/block geometry
  2. swath/DET sizing
  3. DISPCLK/DPPCLK/DCFCLK/DSC delay
  4. VM/DCC row/meta accounting
  5. prefetch search over `VStartup`
  6. urgent bandwidth / immediate flip
  7. watermarks and stutter
  8. final mode-support decision
- `dml314_ModeSupportAndSystemConfigurationFull()` is the best map of the model; it shows which support checks gate `ModeSupport[i][j]` and how the chosen voltage/MPC state is selected.
- `CalculatePrefetchSchedule()` is the core timing feasibility solver; most later bandwidth/flip checks depend on its outputs.
- `CalculateVMAndRowBytes()` is the key bridge between surface layout/tiling and prefetch overhead; it is central for GPUVM/DCC-related failures.

