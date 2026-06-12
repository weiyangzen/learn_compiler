# Chunk Research: chunk_17faa23089d5_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 19907-22124

## Scope

This chunk is a data-only slice of the generated DCN 3.5.1 register shift/mask header. It contains preprocessor constants for bitfield positions and masks; there are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The range starts in the middle of the `FMT0_FMT_BIT_DEPTH_CONTROL` register field definitions, covers complete repeated output-pipe blocks for instances 0 through 3, covers DSCRM, DC perfmon, ODM, and all of OTG0, then ends at the first two field shifts for `OTG1_OTG_STATIC_SCREEN_CONTROL`. The visible range contains 2,218 `#define` lines: 1,108 `__SHIFT` definitions and 1,110 `_MASK` definitions. The shift/mask count differs because the requested line range starts and ends inside register definitions.

## APIs And Data Defined

The public API surface is the macro naming contract used by AMD display register-table code:

- `BLOCK_REGISTER__FIELD__SHIFT` defines the bit offset for a field within a hardware register.
- `BLOCK_REGISTER__FIELD_MASK` defines the field mask for the same field.
- Consumers combine these macros with matching register offsets from `dcn_3_5_1_offset.h` and token-pasting register-access helpers.

Visible register families include:

- `FMT0` tail fields for bit depth, dither random seeds, clamp control, side-by-side stereo, 4:2:0 memory power, and 4:2:2 control.
- Complete `FMT1`, `FMT2`, and `FMT3` formatter blocks, including component clamp lower/upper bounds, dynamic expansion, pixel encoding/subsampling, truncation, spatial and temporal dithering/FRC, random seeds, clamp mode, stereo width, 4:2:0 memory power, and 4:2:2 edge control.
- `DPG0` through `DPG3` display pattern generator blocks, covering enable/mode, dynamic range, bit depth, vertical/horizontal resolution, field polarity, ramp setup, dimensions, RGB/YCbCr colors, x-offset/segment width, and double-buffer status.
- `OPPBUF0` through `OPPBUF3` output-pixel-processor buffer blocks, covering active width, segmentation, overlap, pixel repetition, 3D vertical active-space sizes, dummy RGB data, and segment padding.
- `OPP_PIPE0` through `OPP_PIPE3` pipe control fields for clock enable/status and digital bypass.
- `OPP_PIPE_CRC0` through `OPP_PIPE_CRC3` CRC control, mask, and result fields for ARGB/C components.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL` top-level OPP clock/ABM controls.
- `DSCRM0` through `DSCRM3` DSC forward configuration fields, including OPP ID selection and source pipe routing.
- `DC_PERFMON14` performance counter control, state, perfmon control, counter value, high, and low fields.
- `ODM0` through `ODM3` OPTC input blocks, covering global input enable/control, data-source selection, format, bytes per pixel, width, input clock, memory config, and spare register.
- Full `OTG0` timing generator field coverage: horizontal/vertical totals, blanking, sync, dynamic refresh-rate total control, interrupt status, trigger controls, stereo, interlace, readback/status/counter controls, snapshots, vertical interrupts, CRC windows/data/signature masks, static screen, 3D structure, global swap lock, clocking, vstartup/vupdate/vready, master/global controls, DRR timing status, DTO constants, request control, DSC start position, pipe update status, and spare register.
- `OTG1` begins the same OTG timing generator shape and is complete through CRC signature mask fields, but `OTG1_OTG_STATIC_SCREEN_CONTROL` is only partially visible at the end of the chunk.

## Control Flow

There is no runtime control flow in this chunk. The macros affect behavior indirectly when compiled into AMD display register access code.

Typical consuming flow:

1. A DCN 3.5.1 implementation file includes `dcn_3_5_1_offset.h` and this `dcn_3_5_1_sh_mask.h`.
2. Register table macros select an offset macro for a hardware register and matching `__SHIFT`/`_MASK` macros for its fields.
3. MMIO helper code reads, writes, or updates bitfields by shifting caller-provided values and applying the generated masks.
4. Hardware state changes occur in formatter, pattern generator, OPP, ODM, OTG, DSC routing, perfmon, interrupt, CRC, DRR, stereo, timing, and clock-control paths depending on which consumer uses the macro.

The regular instance pattern is part of the implicit control contract: instance-specific code can select `FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPE_CRCn`, `ODMn`, and `OTGn` tables by pipe or timing-generator index.

## State And Data Effects

This header chunk has no mutable software state. Its constants describe hardware bit layouts that consumers use to mutate or sample display hardware state.

Affected hardware state includes formatter clamp/dither/subsampling controls, DPG test-pattern generation, OPP buffer segmentation and CRC capture, DSC forwarding to OPPs, DC performance counters, ODM input muxing and memory controls, and OTG timing/interrupt/CRC/static-screen/3D/global-sync/DRR state.

Several fields are status or pending bits rather than pure configuration bits, for example formatter double-buffer update pending, DPG double-buffer pending, OPP CRC one-shot pending, OTG interrupt/status bits, OTG update pending bits, global sync lock/status bits, and pipe update pending bits. Consumers must treat read-only, write-one-clear, and pending/status semantics according to the hardware spec and higher-level register helpers; this chunk only supplies positions and masks.

## Dependencies

- The matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; these shift/mask macros are not useful for MMIO without the corresponding register offsets.
- DCN 3.5.1 consumers include files under `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351`, `dc/irq/dcn351`, `dc/hwss/dcn351`, `dc/clk_mgr/dcn35`, and `display/dmub/src`, with direct includes visible in `dmub_dcn351.c` and `irq_service_dcn351.c`.
- Register access depends on the AMD display register-table and bitfield helper conventions used throughout DC, such as token-pasted register names, `REG_SET`/`REG_UPDATE`-style operations, and offset/base-index lookup from generated ASIC headers.
- Field semantics depend on the DCN 3.5.1 hardware register database that generated this file. The header itself does not explain legal values, side effects, reset values, read/write permissions, or synchronization requirements.
- Neighbor chunks of this same file define the preceding and following shift/mask fields for boundary-split registers and define other block families not visible here.

## Risks And Invariants

- Exact macro names are part of the compile-time API. Renaming, deleting, or changing instance numbers can break token-pasting consumers even if the numeric value is unchanged.
- Numeric masks and shifts must remain synchronized. A correct mask with an incorrect shift, or the reverse, can silently program the wrong field bits.
- Repeated instance blocks must preserve instance-specific prefixes. Accidentally copying `OTG0` masks into `OTG1`, or `FMT2` names into `FMT3`, could compile but target the wrong register-table entries.
- Some masks cover the high bit, for example `0x80000000L`, so consumers and generators must preserve unsigned-width expectations and not truncate through signed narrow types.
- Pending/status/clear interrupt fields have side-effect-sensitive semantics in hardware. Generic update code must avoid writing unrelated status bits when programming adjacent configuration fields.
- The chunk starts inside `FMT0_FMT_BIT_DEPTH_CONTROL`, so chunk-local checks will see trailing masks without their corresponding shifts. The chunk also ends inside `OTG1_OTG_STATIC_SCREEN_CONTROL`, so the visible shifts do not have visible masks.
- Because this is generated hardware data, manual edits are high risk. The main invariant is fidelity to the ASIC register specification and consistency with the matching offset header and DCN351 register tables.

## Unresolved Cross-Chunk References

- Lines before 19907 contain the earlier `FMT0_FMT_BIT_DEPTH_CONTROL` shifts and masks for truncation, spatial dithering, temporal dither enable/depth/offset, and FRC selection fields; this chunk only shows the final four masks for that register.
- Lines after 22124 contain the remaining `OTG1_OTG_STATIC_SCREEN_CONTROL` fields and masks, followed by the rest of the OTG1 block and later generated definitions.
- The offset header is required to map these field layouts to actual MMIO addresses, but it is outside this chunk.
- The implementation code that decides when and how to program these fields is outside this chunk, especially formatter, OPP, ODM, OTG, IRQ, DMUB, clock, and resource code for DCN351.
- Legal enum values for multi-bit fields such as pixel encoding, dither modes, CRC source selection, trigger sources, global swap lock modes, DRR update modes, and ODM data-source selection are not defined in this visible range.
