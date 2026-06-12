# Chunk Research: chunk_a16899c339aa_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`  
Line range: 2704-5279

## Scope And Role

This chunk is part of the generated DCN 3.1.4 register offset header for AMD display hardware. It contains preprocessor-only register address definitions and paired `_BASE_IDX` definitions. There are no C functions, structs, executable statements, or runtime branches in this range.

The line range starts in the middle of the Azalia HDA controller/audio register group, covers the Azalia F0 codec root, stream 8-15, and input endpoint 0-7 ranges, then covers DCHUBBUB/VM request offsets, HUBP/HUBPREQ/HUBPRET/cursor/perfmon offsets for instances 0-3, and most DPP0 top/converter/cursor/scaler/color-management offsets. It ends at the beginning of DPP1 top offsets after `regDPP_TOP1_DPP_CRC_VAL_R_G_BASE_IDX`.

The visible API is the macro namespace exported by this header. DCN 3.1.4 display code includes this file and uses macros of the form `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` to build per-block register tables.

## APIs And Macro Surface

Each register offset appears as a pair:

- `#define regNAME 0x....` provides the register offset within the ASIC register map.
- `#define regNAME_BASE_IDX N` selects the base segment used by local register-list macros.

In this chunk, all visible `_BASE_IDX` values are `2`, except the chunk begins with register offset values from the preceding Azalia block and therefore a naive minimum-value scan sees `2` from `_BASE_IDX` definitions. The register offsets in this range run from the continued Azalia register `regAZALIA_INPUT_CRC1_CONTROL2` at `0x03e0` through `regDPP_TOP1_DPP_CRC_VAL_R_G` at `0x0e32`.

Major exported macro families in this chunk include:

- Azalia audio/HDA continuation: input CRC1, CRC0/CRC1 controls/results, memory power control/status.
- Azalia F0 codec root and audio topology: vendor/device ID, revision, channel count, resync FIFO, function parameters, power/reset/control responses, audio port connectivity, GTC group offsets, and stream/index/data register pairs for streams 8-15.
- Azalia F0 input endpoints 0-7: `AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX` and `DATA` register pairs.
- DCHUBBUB SDPIF, return path, hubbub, DC perfmon 5, and VMRQ/VM context registers.
- HUBP instances 0-3: surface configuration, flip/control, viewport, blanking, deadline, clock/state, VMID, request/status, cursor, HUBPRET, and perfmon register groups.
- DPP0: DPP top, CNVC config/current cursor, DSCL scaler, and CM color-management register families including gamut remap, output CSC, degamma, regamma, bias/scale, HDR multiplier, shaper LUT, 3D LUT, memory power, and debug registers.
- DPP0 perfmon 10 and the first DPP1 top registers: control, soft reset, and CRC value R/G.

The address-block comments identify hardware blocks and instance bases. Notable block boundaries visible here are `dce_dc_hda_azf0root_dispdec`, `dce_dc_dchubbubl_hubbub_*`, `dce_dc_dcbubp{0,1,2,3}_dispdec_*`, `dce_dc_dpp0_dispdec_*`, and the opening of `dce_dc_dpp1_dispdec_dpp_top_dispdec`.

## Control Flow

There is no executable control flow in the chunk. The only sequencing is textual and matters to the preprocessor:

- The chunk starts mid-block before the `dce_dc_hda_azf0root_dispdec` address-block comment. Earlier Azalia controller definitions are outside this range.
- Register offset and `_BASE_IDX` macros are emitted in adjacent pairs, which lets register-list macros concatenate names such as `reg ## reg_name` and `reg ## reg_name ## _BASE_IDX`.
- Repeated hardware instances are expanded as separate names, such as `HUBP0_*` through `HUBP3_*`, `HUBPREQ0_*` through `HUBPREQ3_*`, `CURSOR0_0_*` through `CURSOR0_3_*`, and `DC_PERFMON6` through `DC_PERFMON9`.
- The chunk ends before the DPP1 CNVC, DSCL, CM, and later DPP1-related register families are defined. Consumers that instantiate `DPP_REG_LIST_DCN30(1)` depend on later lines for the rest of the DPP1 macro set.

At compile time, including C files expand these macros into numeric initializer values. In `dcn314_resource.c`, helper macros such as `SR(reg_name)` and `SRI(reg_name, block, id)` calculate final addresses as `BASE(reg..._BASE_IDX) + reg...`. `dmub_dcn314.c` similarly uses `REG_OFFSET_EXP(reg_name)` to initialize DMUB register tables.

## State And Data

The chunk encodes static hardware register-map data. It does not own mutable state, but it directly affects the static register tables compiled into the DCN 3.1.4 display driver.

Important data patterns:

- Register offsets are small hex constants representing per-block MMIO offsets.
- `_BASE_IDX` constants select segment index `2` for this chunk's DCN display register space. In the DCN 3.1.4 users observed in this repository, segment 2 maps to `DCN_BASE__INST0_SEG2`, commonly defined as `0x000034C0` in resource/IRQ code.
- Hardware instance spacing is represented by separate offsets rather than runtime arithmetic in this header. For example HUBP instances appear at different offset ranges: HUBP0 around `0x05e5`, HUBP1 around `0x06c1`, HUBP2 around `0x079d`, and HUBP3 around `0x0879`.
- HUBP request groups are dense and repeated across instances, while DPP0 CM contains a large LUT/register table surface, especially degamma/regamma/shaper RAM A/B region definitions and 3D LUT data/control offsets.

Because this is generated register data, the correctness contract is exact symbol spelling plus exact numeric constants. A one-token macro-name or address error can silently point a display block at the wrong MMIO register.

## Dependencies

Direct consumers visible in the repository include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes this header together with `dcn_3_1_4_sh_mask.h` and builds register arrays for audio, DPP, HUBP, HUBBUB, hardware sequencing, and related DCN resources.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`, which includes this header and expands selected offsets into `dmub_srv_dcn314_regs`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, which includes this header with the matching shift/mask file for DCN 3.1.4 interrupt service setup.

The macro values depend on base-segment definitions supplied by the includers, such as `DCN_BASE__INST0_SEG2`. They also depend on matching field definitions in `dcn_3_1_4_sh_mask.h`; offset macros identify registers while shift/mask macros identify bitfields inside those registers.

The register names are consumed indirectly through shared register-list macros from DCN display code, for example DPP, HUBP, HUBBUB, audio, and hardware-sequencer register lists. Those lists rely on exact macro naming conventions and on each register having both the offset macro and its `_BASE_IDX` companion.

## Risks And Edge Cases

- The chunk starts mid-Azalia block. Any per-file analysis must combine this with the previous chunk to describe the full HDA/Azalia controller coverage and to identify the address-block header for the first visible `AZALIA_INPUT_CRC1_*` and `AZALIA_CRC*` definitions.
- The chunk ends mid-DPP1 block. The visible DPP1 macros are only the first three DPP top registers, so DPP1 completeness must be resolved in the next chunk.
- Generated register headers are brittle to manual edits. Changing only `regNAME` or only `regNAME_BASE_IDX` breaks final address calculation in consumers that combine both macros.
- All visible `_BASE_IDX` values are `2`; if an includer defines segment 2 incorrectly, every register in this chunk resolves to the wrong absolute address while still compiling cleanly.
- Repeated instance blocks are easy to misalign. HUBP/HUBPREQ/HUBPRET/CURSOR instance suffixes encode hardware identity in the macro name, so copy-paste or generator errors can route instance 1-3 operations to instance 0 or to the wrong block.
- The DPP0 CM section exposes many indexed LUT/data registers. Offset mistakes in `*_LUT_INDEX`, `*_LUT_DATA`, RAM A/B region, and 3D LUT controls may produce color-management failures that are hard to diagnose from compile-time checks.
- Adjacent DCN versions carry similar symbol names with `reg` or older `mm` prefixes and sometimes different offsets or field sets. Cross-version reuse without the matching offset and shift/mask header can compile but program incompatible hardware addresses or fields.
- There are no local static assertions or validation checks in this header. Detection of bad data depends on build failures from missing macros, runtime hardware behavior, or external generator/regmap validation.

## Unresolved Cross-Chunk References

- Earlier lines define the file guard, licensing, initial Azalia controller/root endpoint groups, and the beginning of the Azalia block continued at line 2704.
- The address-block context for `regAZALIA_INPUT_CRC1_CONTROL2` through `regAZALIA_MEM_PWR_STATUS` is before this chunk.
- Later lines complete the DPP1 register families and likely continue with additional DPP/OPP/OTG/MPC/ODM or related DCN 3.1.4 blocks needed for full resource initialization.
- The matching bitfield definitions in `dcn_3_1_4_sh_mask.h` are outside this chunk and are required to interpret register contents.
- The source generator or upstream ASIC register database is not visible here. If constants are suspected to be wrong, the authoritative fix likely belongs in generated input data rather than in this header by hand.
- Full behavioral impact requires the consuming register-list macro definitions and constructors outside this chunk, especially `DPP_REG_LIST_DCN30`, `HUBP_REG_LIST_DCN30`, `HUBBUB_REG_LIST_DCN31`, audio register lists, and DMUB register-list macros.
