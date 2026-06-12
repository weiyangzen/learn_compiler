# Chunk Research: chunk_43c40d8d7672_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 17721-20179

## Scope

This chunk is a generated register shift/mask header slice for AMD DCN 3.2 MPCC/MCM display color-management hardware. It contains only preprocessor constants: no functions, structs, storage, or executable control flow are defined here.

The chunk begins inside the tail of the `MPCC_OGAM3` gamut-remap register group, then covers complete `dcn_dc_mpc_mpcc_mcm0_dispdec` and `dcn_dc_mpc_mpcc_mcm1_dispdec` address blocks, and ends partway through `dcn_dc_mpc_mpcc_mcm2_dispdec`.

## API Surface

The exported API is a large set of `#define` names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Callers use these constants to compose or decode 32-bit MMIO register values. The companion address header for this ASIC generation is needed to know the actual register offsets; this file only describes bit placement inside those registers.

Visible macro families:

- `MPCC_OGAM3_MPC_GAMUT_REMAP_C13_C14_B` through `C33_C34_B`: final B-bank 16-bit coefficient-pair masks for the output gamut-remap matrix. Each register packs two 16-bit coefficient fields at shifts `0x0` and `0x10`.
- `MPCC_MCM{0,1,2}_MPCC_MCM_SHAPER_*`: shaper LUT mode/current status, per-channel offsets/scales, LUT index/data, write-enable mask, and RAM A/B region descriptors.
- `MPCC_MCM{0,1,2}_MPCC_MCM_3DLUT_*`: 3D LUT mode, LUT size, mode-current status, LUT index/data paths, 30-bit data path, RAM select, read/write controls, output normalization factor, and per-channel output offset/scale fields.
- `MPCC_MCM{0,1,2}_MPCC_MCM_1DLUT_*`: 1D LUT mode/select/current status, LUT index/data/control, RAM A/B start/end/slope/base/offset descriptors, and region LUT offset/segment descriptors.
- `MPCC_MCM{0,1}_MPCC_MCM_MEM_PWR_CTRL`: memory power control/state masks for shaper, 3D LUT, and 1D LUT memories. MCM2 memory power control is not in this chunk.

For MCM0 and MCM1, the chunk includes complete repeated register descriptions:

- shaper RAMA and RAMB regions `0_1` through `32_33`
- 1D LUT RAMA and RAMB regions `0_1` through `32_33`
- memory power control at the end of each block

For MCM2, the chunk includes shaper and 3D LUT groups, then 1D LUT setup through `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_2_3` but stops before that register's final `NUM_SEGMENTS` mask and before later MCM2 1D LUT RAMA/RAMB regions and memory power control.

## Control Flow and Programming Model

There is no C control flow in this chunk. The implied hardware programming flow is visible from the register grouping:

1. Select a target MPCC MCM instance (`MCM0`, `MCM1`, or `MCM2`).
2. Program shaper mode and static per-channel offset/scale.
3. Use LUT index/data registers plus write-enable and RAM-select fields to load shaper RAM A/B region data.
4. Program 3D LUT mode/size, index/data, 30-bit mode if needed, read/write selection, output normalization, and output offset/scale.
5. Program 1D LUT control, index/data, color write/read control, RAM A/B start/end/slope/base/offset, and region descriptors.
6. For complete MCM0/MCM1 blocks, optionally manage or observe backing-memory power state through `MPCC_MCM_MEM_PWR_CTRL`.

The repeated `*_MODE_CURRENT`, `*_SELECT_CURRENT`, and `*_MEM_PWR_STATE` fields imply hardware state readback separate from software-requested mode fields.

## State and Data Representation

Most fields are packed into 32-bit registers:

- Paired 16-bit values commonly use low/high halves with masks `0x0000FFFFL` and `0xFFFF0000L`.
- Region-pair descriptors pack two regions per register. Each region has a LUT offset at bits `0..8` or `16..24` and a segment-count field at bits `12..14` or `28..30`.
- Start control fields use 18-bit start values (`0x0003FFFFL`) plus 7-bit start-segment fields (`0x07F00000L`).
- End control fields commonly pair a 16-bit end value with a high-half slope/base field, depending on the LUT block.
- Offsets commonly use 19-bit masks (`0x0007FFFFL`), while LUT index widths differ by block: shaper index is 8 bits, 3D LUT index is 11 bits, and 1D LUT index is 9 bits.
- Memory power-control fields for MCM0/MCM1 divide the register into force/disable/low-power-mode/state fields for shaper, 3D LUT, and 1D LUT memories.

## Dependencies

This header depends on consumers using matching register address macros and register-access helpers elsewhere in the AMDGPU DC display stack. The macros are data-only and do not include the address, locking, polling, sequencing, or endianness logic needed to safely access hardware.

Likely consumers are generated register tables and DCN color-management code that use register/field macros with `REG_SET`, `REG_UPDATE`, `REG_GET`, or similar AMDGPU DC helper macros. Correct behavior depends on those consumers selecting the same ASIC generation (`dcn_3_2_0`) and matching these masks with the corresponding address definitions.

## Risks

- Because this is generated bitfield data, a single incorrect shift or mask silently corrupts hardware programming. The high repetition makes manual review error-prone.
- Chunk boundaries split logical register groups. The first visible lines omit the earlier `MPCC_OGAM3` A-bank and `C11_C12_B` definitions; the final line omits the last mask for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_2_3`.
- MCM0/MCM1 are complete in this chunk, but MCM2 is incomplete. Any per-instance comparison must include the following chunk before concluding that MCM2 lacks later 1D LUT RAMB or memory power-control fields.
- The `L` suffix assumes these constants are consumed as long integer literals. On kernel-supported architectures this is conventional, but consumers still need to avoid truncating or sign-extending masks through inappropriate intermediate types.
- Several fields are readback/status-like (`*_CURRENT`, `*_STATE`) while nearby fields are control inputs. Treating status masks as writable control bits could produce misleading register writes.

## Unresolved Cross-Chunk References

- Lines before 17721 define the preceding `MPCC_OGAM3` gamut-remap A-bank and the first B-bank pair (`C11_C12_B`), which are needed to understand the full gamut-remap matrix layout.
- Lines after 20179 complete `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_2_3` and continue the remaining MCM2 1D LUT RAMA/RAMB region descriptors and likely MCM2 memory power control.
- Register address definitions are not present in this `_sh_mask.h` slice; they must be resolved from companion DCN 3.2 address headers.
- Behavioral semantics for mode values, LUT sizes, color channel ordering, RAM bank selection, and power-state encodings are not documented in this chunk and require hardware documentation or the consuming AMDGPU DC code.
