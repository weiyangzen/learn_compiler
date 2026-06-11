## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_mode_vba_30.c`
Purpose: DCN3.0 display-mode validation/math engine implementation. It recalculates pipeline clocks, bandwidth, prefetch schedules, VM/PTE/meta fetch timing, watermark timing, DCC behavior, stutter efficiency, DSC delay, and full mode-support decisions for AMD display pipes. The file is explicitly treated as hardware-authored “gospel,” so it favors formula fidelity over kernel style.

Important symbols/configuration:
- `Pipe`: compact per-pipe input bundle passed into scheduling helpers; carries clocks, scan/tiling state, cursor count, interlace, DCC, ODM combine, etc.
- Entry points:
  - `dml30_recalculate()`: runs `ModeSupportAndSystemConfiguration`, progressive/interlace adjustment, `DisplayPipeConfiguration`, then the large recalculation pass.
  - `dml30_ModeSupportAndSystemConfigurationFull()`: full state-space validator across voltage states / MPC combine choices / ODM / DSC / DPP counts.
  - `dml30_CalculateWriteBackDISPCLK()` and `dml30_CalculateBytePerPixelAnd256BBlockSizes()`: exported helpers used both internally and via header.
- Hardware limits/macros:
  - `DCN30_MAX_DSC_IMAGE_WIDTH 5184`
  - `DCN30_MAX_FMT_420_BUFFER_WIDTH 4096`
  - `BPP_INVALID`, `BPP_BLENDED_PIPE`
- Core computational clusters:
  - DSC timing: `dscceComputeDelay()`, `dscComputeDelay()`, `TruncToValidBPP()`
  - Prefetch/VM/meta/PTE scheduling: `CalculatePrefetchSchedule()`, `CalculateVMAndRowBytes()`, `CalculateMetaAndPTETimes()`, `CalculateVMGroupAndRequestTimes()`, `CalculateFlipSchedule()`
  - Clocking: `RoundToDFSGranularityUp/Down()`, `CalculateDCFCLKDeepSleep()`, `UseMinimumDCFCLK()`, `CalculateUrgentLatency()`, `CalculateExtraLatency()`
  - Buffer/swath/DET/DCC: `CalculateSwathWidth()`, `CalculateSwathAndDETConfiguration()`, `CalculateDCCConfiguration()`
  - Watermarks/stutter: `CalculateWatermarksAndDRAMSpeedChangeSupport()`, `CalculateStutterEfficiency()`
  - Dynamic metadata/writeback helpers: `CalculateDynamicMetadataParameters()`, `CalculateWriteBackDelay()`

Dependencies:
- Includes `dc.h`, `../display_mode_lib.h`, `display_mode_vba_30.h`, `../dml_inline_defs.h`.
- Relies heavily on `struct display_mode_lib` and especially `mode_lib->vba` (`struct vba_vars_st`) for nearly all inputs/outputs/state.
- Uses many DML math helpers/macros visible only by name here: `dml_floor`, `dml_ceil`, `dml_round`, `dml_min/max`, `dml_log2`, `ASSERT`, `DTRACE`, `dml_print`.
- Depends on enums from other headers: `source_format_class`, `output_format_class`, `output_encoder_class`, `scan_direction_class`, `dm_swizzle_mode`, `odm_combine_mode`, `clock_change_support`.

Integration role:
- This is the DCN3.0 policy/mechanics layer that converts a candidate display configuration into computed operating points and support flags stored back into `vba`.
- It bridges front-end mode description (formats, ratios, clocks, VM state, writeback, DSC, ODM, DPP topology) with low-level resource decisions: required DISPCLK/DPPCLK/DCFCLK, DRAM/self-refresh allowances, immediate-flip support, and whether a state is valid.
- `dml30_ModeSupportAndSystemConfigurationFull()` appears to be the exhaustive validator; `dml30_recalculate()` is the more direct runtime recomputation path.

Risks:
- Extremely stateful: most helpers both read and write shared `vba` fields, so correctness depends on call ordering and prior initialization.
- Numerical sensitivity: many branch conditions hinge on rounded line counts or quarter-line thresholds; small formula or type changes can flip support decisions.
- Mixed units and implicit conventions: pixels, lines, bytes, requests, clocks, microsecond-like times are interleaved; misreading units is an easy maintenance hazard.
- Some diagnostic logic looks counterintuitive; in `CalculatePrefetchSchedule()`, the dynamic metadata block prints “Not Enough Time” in the branch that sets `*NotEnoughTimeForDynamicMetadata = false`.
- Many `(void)` suppressions indicate shared signatures reused across variants; that reduces warning noise but can hide dead/legacy parameters.
- The file is only partially style-normalized; refactoring for cleanliness could easily change behavior.

Study notes:
- Read top-down in layers:
  1. exported entry points,
  2. swath/DET/DCC geometry helpers,
  3. VM/meta/PTEx row sizing,
  4. prefetch scheduler,
  5. full state-space support search.
- Treat `v->...` arrays as the real ABI of this module; most “outputs” are persisted there.
- `CalculatePrefetchSchedule()` is the core timing feasibility routine; many later support flags reduce to its outputs plus bandwidth checks.
- `dml30_ModeSupportAndSystemConfigurationFull()` is effectively a solver over voltage state, ODM/MPC split, DSC requirement, DPP count, and prefetch mode.
- ODM combine and MPC combine are distinct here: ODM affects backend timing partitioning; MPC/DPP count affects pipe split and DPPCLK needs.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_mode_vba_30.h`
Purpose: public interface for the DCN3.0 VBA implementation in `display_mode_vba_30.c`.

Important symbols/configuration:
- Declares four exported functions:
  - `dml30_recalculate(struct display_mode_lib *mode_lib)`
  - `dml30_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)`
  - `dml30_CalculateWriteBackDISPCLK(...)`
  - `dml30_CalculateBytePerPixelAnd256BBlockSizes(...)`
- Uses a simple include guard `__DML30_DISPLAY_MODE_VBA_H__`.

Dependencies:
- Requires prior visibility of `struct display_mode_lib` and the relevant enums used in function signatures; those come from surrounding DML/DC headers, not this header itself.

Integration role:
- Exposes the main recalculation/validation entry points plus two reusable helper routines for byte-per-pixel/block geometry and writeback DISPCLK estimation.
- Serves as the narrow callable surface of an otherwise mostly file-local implementation.

Risks:
- The header exports only a small subset of the `.c` functionality; consumers must depend on side effects in `mode_lib->vba`, not richer typed result objects.
- Since the header does not include its prerequisite type definitions itself, include-order correctness matters.

Study notes:
- This header is intentionally minimal; the real behavioral contract lives in the shared `display_mode_lib`/`vba` structures and the `.c` implementation.
- The two helper exports are good anchors for understanding shared calculations reused outside the full solver.
