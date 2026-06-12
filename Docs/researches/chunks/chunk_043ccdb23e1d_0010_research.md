# Chunk Research: chunk_043ccdb23e1d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 22689-25271

## Scope

This chunk is a generated-style C header slice containing register field `__SHIFT` and `_MASK` macro definitions for AMD DCN 3.2 display blocks. It exposes no functions, structs, enums, or executable control flow. The usable API surface is the set of preprocessor symbols consumed by AMDGPU/DC register access code to encode, mask, update, and decode hardware register bitfields.

The slice starts in the middle of `ABM2_DC_ABM1_HG_MISC_CTRL` mask definitions and ends in the middle of `OTG1_OTG_V_TOTAL_MAX`. Most definitions are complete register groups, but both chunk boundaries require neighboring chunks to reconstruct the complete per-register macro set.

## API Surface

The exported names follow the local convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field start bit.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask.

Major register families visible in this chunk:

- `ABM2_*` continuation for adaptive backlight/histogram and luma statistics: `ABM2_DC_ABM1_HG_MISC_CTRL` masks, luma sum/min/max/count registers, HG/LS sample-rate registers, HG bin shift/index registers, `HG_RESULT_1` through `HG_RESULT_24`, and `ABM2_DC_ABM1_BL_MASTER_LOCK`.
- `ABM3_*` full address block `dcn_dc_opp_abm3_dispdec`: PWM ambient/user/target/current/final/minimum duty fields, PWM ABM control, PWM group lock/update controls, ABM control, ACE offset/slope and thresholds, HGLS read-progress/status, histogram/luma statistic controls and results, and ABM master lock.
- OPP pipe instances 0-3: repeated `DPG<n>`, `FMT<n>`, `OPPBUF<n>`, `OPP_PIPE<n>`, and `OPP_PIPE_CRC<n>` macro sets for display pattern generator, formatter clamp/dither/control, OPP buffer, OPP pipe, and pipe CRC controls/results.
- `DSCRM0` through `DSCRM3`: `DSCRM_DSC_FORWARD_CONFIG` bitfields for DSC forwarding selection/control per instance.
- `OPP_TOP_*`: top-level clock-control and ABM-control fields.
- ODM instances 0-3: `ODM<n>_OPTC_INPUT_GLOBAL_CONTROL`, data source selection, data format, bytes per pixel, width, input clock, memory config, and spare register fields.
- `OTG0_*` full `dcn_dc_optc_otg0_dispdec` block in this slice: horizontal/vertical timing, sync, triggers, force/count controls, stereo/interlace/status/snapshot, interrupts, double-buffer/update locks, CRC windows/results/masks, static-screen control, 3D/GSL/global sync, global update controls, DRR timing/status/ranges, DTO constants, DSC start position, pipe update status, and spare register fields.
- Beginning of `OTG1_*`: horizontal timing and sync controls plus `V_TOTAL`, `V_TOTAL_MIN`, and the first shift macro for `V_TOTAL_MAX`.

The macro values are fixed register ABI constants. Common field widths visible here include 1-bit enables/locks, 10- to 17-bit pixel/luma/PWM values, 15-bit timing/window coordinates using masks like `0x00007FFFL` and `0x7FFF0000L`, full 32-bit payload/result registers using `0xFFFFFFFFL`, and high-bit lock/update flags using `0x80000000L`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. Driver code includes this header, usually through the ASIC register include stack.
2. Register helper macros/functions combine a caller-provided value with the matching `__SHIFT` and `_MASK`.
3. The resulting bit pattern is written to, or read from, memory-mapped DCN display registers.

Hardware sequencing is implied by register groups rather than implemented here. Lock/update-pending fields such as `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, `OTG_MASTER_UPDATE_LOCK`, and `GLOBAL_UPDATE_LOCK_EN` indicate that callers must coordinate writes with frame boundaries and update locks in implementation chunks outside this header.

## State Model

This header stores no C state. It names hardware state bits:

- ABM/HGLS state: histogram/luma accumulation, read-progress flags, missed-frame indicators, sample-rate counters, bin layout selection, register locks, and master-lock bypass controls.
- PWM/backlight state: ambient/user/target/current/final/minimum duty-cycle fields and automatic ABM/current-level update controls.
- OPP formatter state: clamp range, dynamic expansion, dithering, stereo side-by-side control, memory layout for 4:2:0/4:2:2 handling, and OPP buffer parameters.
- CRC/debug state: OPP pipe CRC controls/results and OTG CRC window/data/mask definitions.
- ODM/OTG timing state: data-source selection, timing totals, sync windows, vertical interrupt positions, stereo/interlace state, snapshot state, GSL/global-sync status, DRR state, DTO constants, and update-pending status.

Because these are hardware-backed registers, the authoritative mutable state is in the display engine. The macros are only symbolic views over that state.

## Dependencies

Direct dependencies are only the C preprocessor and any consumer code that references these exact macro names. The generated naming convention depends on matching register address headers and register list structures elsewhere in the AMDGPU DCN tree. Typical downstream dependencies include:

- register write/read helpers that expect paired `__SHIFT` and `_MASK` symbols;
- DCN ABM, OPP, ODM, and OPTC/OTG implementation code that maps logical display operations to these register fields;
- hardware documentation or generated register databases that define the bit positions used here.

No standard-library, kernel, or local function symbols are invoked in this chunk.

## Risks

- Boundary incompleteness: line 22689 begins after the `ABM2_DC_ABM1_HG_MISC_CTRL` shift definitions, and line 25271 ends before the matching `OTG1_OTG_V_TOTAL_MAX_MASK`; consumers need adjacent chunks for complete per-register analysis.
- Copy/paste or generator consistency risk: many instances repeat the same field layout across numbered blocks (`FMT0`-`FMT3`, `ODM0`-`ODM3`, `OTG0`/`OTG1`). A single incorrect bit value can silently corrupt hardware programming.
- Naming anomaly: `ABM3_BL1_PWM_BL_UPDATE_SAMPLE_RATE` uses field names `ABM1_HGLS_REG_LOCK` for the high-bit lock field, which may be intentional shared naming or a generated-name inconsistency that downstream code must match exactly.
- Signedness/width risk: constants use the `L` suffix and include high-bit masks such as `0x80000000L` and full masks such as `0xFFFFFFFFL`; callers should use unsigned-safe register types to avoid sign-extension surprises on platforms where `long` width or signed conversions matter.
- Concurrency/update risk: lock, update-pending, clear, interrupt-mask, and frame-start update fields represent hardware synchronization points. Misusing the masks can cause missed frame events, stale double-buffered values, or update races, but the safe sequencing lives outside this header.

## Unresolved Cross-Chunk References

- Previous chunk must provide the comment and all shift definitions for `ABM2_DC_ABM1_HG_MISC_CTRL` at lines immediately before 22689, plus the earlier `ABM2` ABM/ACE/HGLS register context.
- Next chunk must provide `OTG1_OTG_V_TOTAL_MAX_MASK` and the remainder of the `OTG1` timing/control block after line 25271.
- Whole-file merge should correlate these `_MASK`/`__SHIFT` symbols with the corresponding address-definition header, because this chunk contains field encodings but not register offsets.
- Consumer behavior for ABM, OPP, ODM, and OTG programming is not visible here; it must be resolved in DCN implementation source files that use these macros.
