# Chunk Research: chunk_7f32e1f9a150_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 22397-24919

## Scope

This chunk is a generated-style DCN 2.0 register shift/mask header slice. It contains preprocessor constants only: no functions, types, inline helpers, storage definitions, or executable control flow. The macros define bit shifts and masks for AMD display pipeline register fields used by driver register programming helpers elsewhere in the tree.

The chunk starts inside `CM3_CM_BLNDGAM_RAMA_REGION_32_33` and ends inside `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_32_33`, so both boundary register blocks are incomplete in this chunk.

## API Surface

The exposed API is a large set of `#define` constants following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are intended for C preprocessor consumption by AMD display register-field helpers such as `SF(...)` and register-write macros in DCN code. The source file itself does not define those helpers; it supplies the mask/shift tokens that other headers and C files bind into per-IP register tables.

Major macro groups visible in this chunk:

- `CM3_CM_BLNDGAM_*`: blend gamma RAM B programming plus the tail of RAM A region 32/33. Fields cover region start, start segment, linear slope, end, end slope/base, and paired region LUT offsets/segment counts.
- `CM3_CM_*`: color-management controls for HDR multiply coefficient, memory power control/status, dealpha, coefficient format, shaper control, shaper offsets/scales, shaper LUT index/data/write-enable mask, shaper RAM A/B regions, 3D LUT mode/index/data/read-write control, output normalization/offsets, and test debug index/data.
- `DC_PERFMON16_*`: performance counter and perfmon control/state/value fields for a DPP3 perfmon address block.
- `MPCC0_MPCC_*` through `MPCC7_MPCC_*`: repeated multi-plane compositor channel fields for top/bottom selection, OPP id, blend/control modes, stereo/mux status control, update-lock selection, gains, background color channels, memory power, stall status, and status.
- `MPC_*`: global MPC configuration fields for clock/reset, CRC control/selection/results, perfmon event control, bypass background values, stall grace window, host-read control, pending-taken status, update acknowledgements, output muxing, and denormalization/clamp settings.
- `ADR_*`, `CFG_*`, `CUR_*` vupdate-lock set fields: register bitmaps for address/config/current vertical update lock sets 0 through 5.
- `MPCC_OGAM0_MPCC_OGAM_*`: output gamma block 0 controls including mode, LUT index/data/RAM control, RAM A/RAM B start/slope/end/region layout.

The line range contains approximately 2,126 `#define` entries. Numeric constants are 32-bit masks with `L` suffixes and hexadecimal shifts; consumers should treat them as register layout data, not as algorithmic logic.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and mirrors hardware register address-block organization:

1. Complete the tail of CM3 blend-gamma RAM A region 32/33.
2. Define CM3 blend-gamma RAM B and color-management/shaper/3D-LUT field layouts.
3. Enter `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` and define perfmon fields.
4. Define repeated MPCC instance blocks 0 through 7.
5. Enter `dce_dc_mpc_mpc_cfg_dispdec` and define global MPC fields plus output path fields.
6. Enter `dce_dc_mpc_mpcc_ogam0_dispdec` and define MPCC OGAM0 fields, ending mid-register.

Any effective control flow is in downstream code that reads or writes registers using these constants.

## State And Data Model

The chunk represents static hardware state layout:

- Register fields are encoded as bit positions (`__SHIFT`) and bit masks (`_MASK`).
- Paired region registers generally encode two regions per register: low region fields use shift `0x0`/`0xc` with masks such as `0x000001FFL` and `0x00007000L`; high region fields use shift `0x10`/`0x1c` with masks such as `0x01FF0000L` and `0x70000000L`.
- Per-channel RGB/BGR blocks repeat the same layout for `_B`, `_G`, and `_R` channel suffixes.
- MPCC instance blocks 0-7 repeat identical field names under instance-specific prefixes, implying indexed hardware channels selected by macro prefix rather than by C arrays in this file.
- Memory power fields expose force/shutdown/light-sleep controls and status bits for CM3 and MPCC sub-blocks.
- Status fields expose read-only or observational hardware state such as idle, busy, top/bottom selection status, update-pending status, and stall status. The header does not encode access direction; that knowledge must come from register documentation or caller behavior.

There is no mutable C state in the file. State changes happen only when external driver code applies these masks and shifts to MMIO register values.

## Dependencies

Direct dependencies visible in the chunk are limited to preprocessor naming conventions and hardware register layout. The chunk has no `#include` directives, no type references, and no functions.

Downstream dependencies inferred from repository references:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`, and other DCN 2.0 display files include `dcn/dcn_2_0_0_sh_mask.h`.
- MPC-related headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.h` reference fields from this chunk with macros like `SF(MPCC0_MPCC_CONTROL, MPCC_BG_BPC, mask_sh)` and `SF(MPCC_OGAM0_MPCC_OGAM_MODE, MPCC_OGAM_MODE, mask_sh)`.
- Register address macros are expected to come from the companion DCN 2.0 offset header, while this file supplies masks and shifts. Correct use requires matching offset and sh/mask headers from the same ASIC register generation.

## Risks

- Because this is generated hardware layout data, a single wrong mask or shift silently corrupts MMIO programming and can produce display corruption, hangs, bad blending, incorrect gamma/color output, broken CRC/perfmon reads, or power-management failures.
- The repeated MPCC0-MPCC7 and RAM region patterns are high-risk for copy/paste or generator drift. Field names differ mainly by numeric prefix or channel suffix, so review by visual inspection is error-prone.
- Boundary chunks are incomplete: this chunk lacks the first `CM3_CM_BLNDGAM_RAMA_REGION_32_33` shift line at 22396 and lacks the final masks for `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_32_33` at 24920-24924. A merged report must not treat either boundary register as fully covered here.
- Some constants represent status fields while others represent control fields, but the macro names do not enforce read/write semantics. Misuse depends on downstream call sites.
- Cross-generation headers define similar field names for later DCN versions. Mixing DCN 2.0 offsets with non-2.0 masks, or vice versa, would create hard-to-diagnose register programming errors.

## Unresolved Cross-Chunk References

- Lines before 22397 contain the beginning of `CM3_CM_BLNDGAM_RAMA_REGION_32_33`, including `CM3_CM_BLNDGAM_RAMA_EXP_REGION32_LUT_OFFSET__SHIFT` at line 22396 and the preceding RAM A region sequence. Full blend-gamma RAM A coverage depends on the prior chunk.
- Lines after 24919 complete `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_32_33` with region 33 segment shift and all masks, then continue into the `MPCC_OGAM1` address block. Full OGAM0 RAM B coverage and the transition to OGAM1 depend on the next chunk.
- Companion register offsets and base indices are outside this chunk, likely in `dcn_2_0_0_offset.h`; this chunk alone cannot map field masks to MMIO addresses.
- The semantic meaning of enumerated values for mode fields such as `MPCC_MODE`, `MPCC_ALPHA_BLND_MODE`, `CM_SHAPER_LUT_MODE`, `CM_3DLUT_MODE`, and `MPCC_OGAM_MODE` is not present in this header slice and must be resolved from driver logic or hardware documentation.
