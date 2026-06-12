# Chunk Research: chunk_22bdd6641693_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`  
Line range: 12637-15150

## Scope And Shape

This chunk is a generated-style AMD DCN 2.0.1 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, storage, includes, conditional compilation, or executable statements are visible in this range. The API surface is the set of `#define` names ending in `__SHIFT` and `_MASK`, grouped by register comments and hardware address-block comments.

The chunk starts in the middle of the `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` definition group, continues through full `MPCC_OGAM3` and `MPCC_OGAM4` output-gamma blocks, then covers MPC output CSC, OPP formatter/display pattern/buffer/pipe blocks, ODM input blocks, nearly all of the `OTG0` timing generator block, and the beginning of the `OTG1` timing generator block. The final visible line is the mask for `OTG1_OTG_PIXEL_DATA_READBACK0__OTG_PIXEL_DATA_BLUE_CB`, so the `OTG1` readback group and later `OTG1` registers continue outside this chunk.

## Macro API Surface

The macros expose bitfield metadata for register access helpers elsewhere in the AMDGPU display stack. Each field normally has:

- a `REGISTER__FIELD__SHIFT` constant giving the low bit position;
- a `REGISTER__FIELD_MASK` constant giving the field bit mask as a long integer literal;
- grouping comments naming the underlying register, for example `//OTG0_OTG_CONTROL`;
- address-block comments naming the decoded hardware block, for example `// addressBlock: dce_dc_optc_otg0_dispdec`.

Visible API families include:

- `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_22_23` through `REGION_32_33`, plus trailing `REGION_20_21` masks at the chunk start. These define LUT offsets and segment counts for output gamma RAM B regions.
- Full `MPCC_OGAM3_*` and `MPCC_OGAM4_*` families under `dce_dc_mpc_mpcc_ogam3_dispdec` and `dce_dc_mpc_mpcc_ogam4_dispdec`. Each instance defines mode, LUT index/data, LUT RAM control, RAM A/RAM B start/slope/end controls for blue/green/red channels, and paired region descriptors `0_1` through `32_33`.
- `MPC_OUT_CSC_*` macros under `dce_dc_mpc_mpc_ocsc_dispdec`, covering coefficient format and two output CSC instances, `MPC_OUT0` and `MPC_OUT1`. Coefficients are split across `C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`, `C31_C32`, and `C33_C34`, each with A/B coefficient banks.
- `FMT0_*` and `FMT1_*` macros under OPP formatter address blocks. These define component clamp ranges, dynamic expansion, formatter control, bit depth and dithering controls, dither random seeds, clamp control, side-by-side stereo, 4:2:0 memory, and 4:2:2 control fields.
- `DPG0_*` and `DPG1_*` macros for display pattern generator control, ramp setup, dimensions, RGB/YCbCr colors, offset segments, and status.
- `OPPBUF0_*` and `OPPBUF1_*` macros for OPP buffer control and 3D parameters, plus `OPP_PIPE0_OPP_PIPE_CONTROL`, `OPP_PIPE1_OPP_PIPE_CONTROL`, and `OPP_TOP_CLK_CONTROL`.
- `ODM0_OPTC_*` and `ODM1_OPTC_*` macros for OPTC input global control, data source selection, data format, bytes-per-pixel, width, input clock, and spare registers.
- `OTG0_*` macros for the first output timing generator. This is the largest visible block and includes horizontal/vertical timing, dynamic refresh-rate totals, event/status/interrupt fields, trigger controls, force-count controls, stereo/interlace/blanking controls, readback/status counters, snapshot controls, double-buffer/update locks, color registers, vertical interrupts, CRC controls/data/windows, static-screen detection, 3D structure, global sync lock, master update lock, global sync control, timing range status, DRR request controls, DSC start position, and spare register fields.
- Beginning `OTG1_*` macros for the second timing generator: horizontal/vertical timing, trigger A/B, force count, stereo force next eye, OTG control, blank/interlace status, and the first readback field group.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time symbol resolution:

1. This header is included by DCN 2.0.1 register programming code.
2. Call sites select a register macro namespace, such as `OTG0_OTG_CONTROL`, and a field macro suffix, such as `OTG_MASTER_EN`.
3. Register helper macros/functions use the `_MASK` and `__SHIFT` values to construct writes, extract reads, or clear/set specific hardware fields.

Hardware sequencing is implied by register semantics but not implemented here. For example, update-lock, interrupt-ack, trigger-clear, CRC, LUT write-enable, and status fields are represented only as bit positions and masks. Any ordering constraints must be enforced by source chunks containing the register access code.

## State Modeled By The Constants

The constants describe externally visible hardware register state rather than C program state.

- OGAM state: per-MPCC output gamma mode, LUT index/data, RAM select/write enable/config status, region start/slope/end parameters, and RAM A/RAM B region layout. Region macros encode two regions per 32-bit register with low region fields at shifts `0x0`/`0xc` and high region fields at `0x10`/`0x1c`.
- CSC state: output color-space conversion coefficient format and per-output coefficient banks. The A/B coefficient-bank split suggests double-buffered or alternate coefficient storage, but this chunk only exposes field layout.
- Formatter state: clamp minima/maxima, dynamic expansion mode, dithering depth/mode/random-enable, dither seeds, pixel encoding controls, stereo formatting, and chroma subsampling related controls.
- Pattern/buffer/pipe state: DPG test pattern configuration and colors, OPP buffer size/boundary/3D parameters, pipe enable/status/control fields, and OPP top-level clock controls.
- ODM/OPTC input state: data source, format, bytes per pixel, width, clock control, and global input controls for ODM instances.
- OTG state: active timing totals, blank/sync windows, dynamic vertical total range, event and interrupt state, trigger routing and manual triggers, force-count requests, stereo/interlace state, counters, snapshot state, vertical interrupt positions, CRC capture windows/results, global sync lock state, static screen detection, DRR, and DSC start positioning.

Several visible fields are likely write-one-to-clear or side-effect controls by name, including interrupt acknowledgements/clears, trigger clear bits, force-count clear, CRC continue/clear style fields, update locks, and snapshot controls. The exact access semantics are not defined in this header.

## Dependencies And Integration Points

This chunk depends on matching register address definitions elsewhere, typically sibling generated headers such as offset/address headers for `dcn_2_0_1`. These shift/mask macros are only useful when paired with the correct register address macros and register access helpers.

Expected consumers are AMDGPU DC/DCN display code paths that program:

- MPCC output gamma LUTs and region descriptors;
- MPC output color-space conversion;
- OPP formatter, pattern generator, buffer, and pipe controls;
- ODM/OPTC input routing;
- OPTC/OTG timing, synchronization, interrupt, CRC, and DRR behavior.

The naming convention is itself an integration contract. Consumers often use token-pasting helper macros, so register, field, instance, and suffix spelling must remain exactly aligned with offset headers and register lists.

## Risks And Fragile Points

- Chunk boundary risk: line 12637 starts after the beginning of the `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` group, and line 15150 ends inside `OTG1_OTG_PIXEL_DATA_READBACK0`. A merged report must consult adjacent chunks for complete register groups.
- Generated constant risk: a single wrong shift or mask silently corrupts hardware programming. There is no type checking, range checking, or compile-time relation between a mask and its shift.
- Instance-copy risk: many blocks are near-identical across instances (`OGAM3`/`OGAM4`, `FMT0`/`FMT1`, `DPG0`/`DPG1`, `ODM0`/`ODM1`, `OTG0`/`OTG1`). Copy or generation errors can affect one instance while appearing structurally correct.
- Field-width risk: several fields use packed multi-field masks such as `0xFFFF0000L`, `0x7FFF0000L`, `0x70000000L`, and `0x80000000L`. Callers must not pass unshifted values wider than the mask permits.
- Side-effect field risk: status/ack/clear/update-lock/trigger fields are exposed as plain masks, indistinguishable from passive configuration fields at the macro level. Incorrect read-modify-write behavior in consumers could clear interrupts, trigger events, or hold display updates locked.
- Cross-header alignment risk: these `_MASK` and `__SHIFT` names must match register offsets and field lists in companion headers. A mismatch can compile but program the wrong hardware register or bitfield.
- Hardware documentation dependency: this file does not define legal enum values for mode/source/select fields, only bit positions. Callers must obtain valid values from hardware documentation or higher-level driver definitions.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the complete `MPCC_OGAM2` block, especially `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` shifts and earlier RAM A/RAM B definitions.
- Earlier chunks likely define `MPCC_OGAM0`, `MPCC_OGAM1`, and earlier `MPCC_OGAM2` mode/LUT/control/start/slope/end fields, needed to compare instance consistency across all MPCC output-gamma blocks.
- Later chunks are needed to finish `OTG1_OTG_PIXEL_DATA_READBACK0`, the rest of the `OTG1` timing generator block, and any following OTG/OPTC instances.
- Companion source chunks outside this header are needed to identify actual helper APIs that consume these macros, the legal field values, and the sequencing requirements for LUT writes, update locks, CRC capture, interrupts, dynamic refresh rate, and global sync lock programming.
