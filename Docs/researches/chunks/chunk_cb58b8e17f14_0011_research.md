# Chunk Research: chunk_cb58b8e17f14_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 25153-27742

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 shift/mask register-field header. It contains C preprocessor constants only: `__SHIFT` values and `_MASK` values for display pipe register fields. There are no functions, structs, enums, executable statements, or include boundaries in this range.

The slice starts at the last `_MASK` define of `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS`, then covers the rest of the ABM1 field groups, complete ABM2 and ABM3 blocks, four OPP/FMT/DPG/OPPBUF/OPP pipe/OPP pipe CRC instance groups, DSCRM0-2 forwarding fields, OPP top/perfmon fields, ODM0-3 fields, and most of the first OTG0 timing-generator block through the first two masks of `OTG0_OTG_CRC_CNTL`. The `_MASK` definitions for the rest of `OTG0_OTG_CRC_CNTL` continue after the requested line range.

## APIs And Data Defined

- The public API surface is a set of macro names following `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range has 2,111 `#define` lines: 1,062 shift constants and 1,049 mask constants. The mismatch is expected because the requested range starts and ends inside register groups.
- ABM fields cover adaptive backlight and luma/histogram control for ABM1, ABM2, and ABM3. Visible data includes PWM levels, duty-cycle limits, ABM enable/control bits, sample-rate counters, group locks, ACE slope/threshold controls, HGLS readback/progress status, luma statistics, histogram bin/index/result registers, and master-lock bits.
- DPG/FMT/OPPBUF/OPP pipe fields repeat for OPP instances 0-3. They define display pattern generator control, ramp/color/dimension/status fields; formatter clamp, dynamic expansion, bit-depth reduction, dithering, stereo, 4:2:0 mapping, and 4:2:2 edge-pixel fields; OPP buffer active width, segmentation, overlap, pixel repetition, and 3D parameters; OPP pipe clock control; and OPP pipe CRC control/result fields.
- DSCRM fields expose DSC forward routing controls for DSCRM0-2, including DSC forward enable, source select, memory power state, and memory power force.
- OPP top and performance monitor fields include OPP clock force/disable/gate controls, ABM mux selection, perf counter enable/reset/selection/state, manual trigger, event trace, overflow, clear, and low/high counter-value registers.
- ODM fields cover ODM0-3 input global control, data-source segment selection, data format/DSC mode, bytes-per-pixel, width/segment width, input clock control, memory config, and spare register fields.
- OTG0 fields visible here define horizontal and vertical timing totals/blank/sync positions, variable refresh and vtotal interrupt status fields, trigger A/B controls, force-count controls, flow control, stereo control/status, interlace control/status, pixel readback, status and counter readback, update/double-buffer controls, master enable, vertical interrupt 0-2 controls, and the beginning of CRC control.

## Control Flow

There is no runtime control flow in this header chunk. Runtime code uses these constants indirectly through register-list and field-list macros:

1. DCN315 resource setup includes `dcn_3_1_5_offset.h` and this matching shift/mask header.
2. Resource code builds per-block register descriptors from the offset header and shift/mask structs from token-pasted macro names in this header.
3. Display code calls MMIO helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_READ`, and related multi-field forms against those descriptors.
4. The helper layer combines a field value with the matching shift and mask before writes, or masks/shifts register values after reads.

Visible consumers in this repository include `dcn315_resource.c`, which initializes `abm_shift`/`abm_mask`, `opp_shift`/`opp_mask`, and `optc_shift`/`optc_mask` from macros that resolve into this header's names. `dmub_abm_create()` receives the ABM tables for each timing generator, `dcn20_opp_construct()` receives the OPP tables for four OPP instances, and timing-generator objects receive the OPTC/OTG/ODM tables through `struct optc`.

## State And Data Effects

- The header itself has no mutable state and performs no hardware access.
- ABM consumers use these constants to manipulate backlight PWM state, ambient/user/target/current ABM levels, duty-cycle calculations, sample-rate counters, HGLS readback locks, luma-statistics readback, histogram collection, and ACE configuration.
- OPP consumers use the FMT, DPG, OPPBUF, OPP pipe, and OPP pipe CRC fields to program output formatting, bit-depth reduction, dithering seeds, clamping, chroma subsampling, test-pattern generation, pipe clocking, buffer segmentation/overlap, and output CRC capture.
- DSCRM and OPP top fields influence DSC forwarding and OPP-level clocking/performance-monitor state.
- ODM/OPTC/OTG consumers use the visible fields to select OPP segment sources, configure ODM combine/DSC data formatting, program stream timing, handle vblank/vupdate/interrupt windows, manage update locks and double-buffer pending status, control stereo/interlace behavior, and configure or read CRC-related state.
- Repeated instance blocks are part of the state model: the same logical fields are replicated for ABM2/ABM3, OPP/FMT/DPG/OPPBUF/CRC instances 0-3, ODM0-3, and OTG0. Consumers rely on the macro prefixes to bind one logical field layout to the correct hardware instance.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes this header and `dcn_3_1_5_offset.h`, then initializes DCN315 ABM, OPP, and OPTC shift/mask tables from generated macro lists.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h` is the paired offset header. This chunk supplies bit positions and masks only, not MMIO addresses.
- ABM field lists and runtime object shapes come from `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h` and the DMUB ABM implementation under `sources/linux/drivers/gpu/drm/amd/display/dc/dce/`.
- OPP field lists and runtime operations come from `sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn10/dcn10_opp.h`, `sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.h`, and their implementation files. These use `OPP_MASK_SH_LIST_DCN20` and related token-pasting macros against instance-0 names, then pair them with per-instance register offsets.
- OPTC/ODM/OTG consumers are defined in `sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn10/dcn10_optc.h`, `sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn31/dcn31_optc.h`, and the corresponding implementation files. `OPTC_COMMON_MASK_SH_LIST_DCN3_1` maps visible ODM0 and OTG0 fields into timing-generator shift/mask structs.
- DCN315 GPIO factory/translate code also includes this header, although the fields in this particular chunk are display pipeline fields rather than the GPIO-focused fields most relevant to that code.

## Risks And Invariants

- Numeric fidelity is the core invariant. Wrong shifts or masks still compile but can silently program the wrong hardware bits.
- Shift and mask pairs must remain aligned. For example, high-bit lock, pending, clear, and status fields often sit near bits `0x1c`-`0x1f`; a one-bit error can turn a status read into an unintended clear or lock operation.
- Macro names are API names. Token-pasting consumers depend on exact register prefixes, field names, and suffixes, so renaming a generated macro breaks builds even if the numeric value is unchanged.
- Instance prefixes must not be normalized by hand. Names such as `ABM2_DC_ABM1_*` reflect generated hardware naming, and consumers expect those exact names.
- Repeated OPP, FMT, DPG, OPPBUF, OPP pipe CRC, ODM, and ABM instance layouts are easy to corrupt with copy/paste changes. A value copied from the wrong instance can direct runtime programming to an unintended pipe or block.
- Many fields represent timing-sensitive update, double-buffer, interrupt, and CRC controls. Incorrect masks around `*_UPDATE_PENDING`, `*_UPDATE_LOCK`, vertical interrupt clear/status, OTG trigger, and CRC control fields can cause stale state, missed interrupts, bad scanout timing, or broken CRC validation.
- This is a generated ASIC register contract. Manual edits are brittle because regeneration can overwrite them and because nearby generated headers for related ASICs are similar but not interchangeable.
- The chunk is not standalone: it begins after the start of the `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS` group and ends before the complete `OTG0_OTG_CRC_CNTL` mask set.

## Unresolved Cross-Chunk References

- Lines before 25153 contain the address-block context for ABM1 and the shift definitions plus most masks for `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS`; this chunk begins with only the final mask from that register.
- Lines after 27742 contain the remaining masks for `OTG0_OTG_CRC_CNTL`, later OTG CRC/data/window registers, any remaining OPTC/OTG blocks, and the closing part of the generated header.
- Absolute register addresses, base indices, and per-instance address mapping are outside this chunk in `dcn_3_1_5_offset.h`.
- Valid enum values, write sequencing, latch timing, and hardware side effects are not encoded in this header; they must be inferred from OPP, ABM, OPTC, DMUB, and hardware documentation.
- Some defined fields may exist for generated completeness even if the visible DCN315 resource lists initialize only a subset into runtime structs.
