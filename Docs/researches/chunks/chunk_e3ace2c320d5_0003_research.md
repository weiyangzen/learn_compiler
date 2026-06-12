# Chunk Research: chunk_e3ace2c320d5_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 5162-7655

## Scope

This chunk is a contiguous slice of a generated AMD DCN 3.2.0 register-offset header. It contains only preprocessor `#define` constants and `// addressBlock` comments; it does not introduce C functions, structs, enums, executable statements, or conditional compilation.

The requested range starts inside the `dcn_dc_mpc_mpcc_ogam1_dispdec` address block, after the `regMPCC_OGAM1_MPCC_OGAM_CONTROL` address macro that appears just before this chunk. It then covers complete `MPCC_OGAM2`, `MPCC_OGAM3`, `MPCC_MCM0` through `MPCC_MCM3`, `MPC_OCSC`, `ABM0` through `ABM3`, and early `OPP` pipe blocks for instances 0, 1, and the start of instance 2. The range ends inside `dcn_dc_opp_fmt2_dispdec` after `regFMT2_FMT_CLAMP_COMPONENT_B`, before the corresponding `_BASE_IDX` and remaining FMT2/OPP2 macros in the next chunk.

## APIs And Data Contract

The public surface is a set of macro names consumed by AMDGPU display code and generated register-list headers. Each logical register offset normally appears as a pair:

```c
#define regBLOCK_REGISTER_NAME             0x....
#define regBLOCK_REGISTER_NAME_BASE_IDX    N
```

The first macro is the register's encoded offset. The `_BASE_IDX` macro selects the register base table index used by AMD's register access helpers. This chunk uses two visible base-index domains:

- `BASE_IDX 3` for MPC-side blocks such as MPCC OGAM, MPCC MCM, MPC OCSC, and ABM aliases in this range.
- `BASE_IDX 2` for OPP-side blocks such as DPG, FMT, OPPBUF, OPP_PIPE, and OPP_PIPE_CRC.

Major macro groups visible in this chunk:

- `regMPCC_OGAM1_*`, beginning mid-instance at `regMPCC_OGAM1_MPCC_OGAM_CONTROL_BASE_IDX`, then OGAM LUT, RAMA/RAMB piecewise curve registers, and gamut-remap coefficient registers through `regMPCC_OGAM1_MPC_GAMUT_REMAP_C33_C34_B`.
- Complete `regMPCC_OGAM2_*` and `regMPCC_OGAM3_*` groups, each containing OGAM control/LUT registers, RAMA/RAMB start/end/offset/region registers, gamut-remap mode/format, and matrix coefficient pairs.
- Complete `regMPCC_MCM0_*` through `regMPCC_MCM3_*` groups. Each MCM instance includes shaper controls and LUT windows, shaper RAMA/RAMB regions, 3D LUT control/data windows, 1D LUT controls and RAMA/RAMB regions, and `MPCC_MCM_MEM_PWR_CTRL`.
- `regMPC_OCSC_*` output color-space conversion registers for OCSC instances 0 through 5, with control, C11-C12/C33-C34 coefficient pairs, and readback-register/data macros.
- `regABM0_*` through `regABM3_*` ambient/backlight modulation blocks, each with ABM control, backlight/current/gain/target registers, pipe/channel selection, histogram controls, 25 histogram result registers, and `BL_MASTER_LOCK`.
- OPP pipeline instance 0 and 1 blocks: `DPG`, `FMT`, `OPPBUF`, `OPP_PIPE`, and `OPP_PIPE_CRC`.
- Start of OPP pipeline instance 2: complete `DPG2` and first three `FMT2` clamp-component address macros.

The macros are compile-time register-map constants. Their contract is positional and naming-based: generated register tables and hand-written `REG()`/`SRI()`-style macros expect exact symbol spellings, matching offsets, and matching base indexes.

## Control Flow

There is no executable control flow in this line range. The compile-time flow is simple macro substitution: consumers include this header, expand a register macro name to an integer offset and a `_BASE_IDX` macro to a base-index selector, then pass those values into AMDGPU register access helpers.

Runtime control flow is therefore indirect and outside this chunk. Likely consumers configure display hardware features represented by the macro names:

- MPCC OGAM and MCM color-management paths for output gamma, shaper LUTs, 3D LUTs, 1D LUTs, gamut remapping, and memory power control.
- MPC OCSC matrix programming and coefficient readback.
- ABM histogram/backlight control paths for panel power and adaptive backlight behavior.
- OPP display-pipe formatter, test-pattern generator, output-buffer, pipe-control, and CRC paths.

Because this header only supplies numeric constants, sequencing constraints such as LUT index/data programming order, lock/update ordering, histogram read timing, and CRC capture order must be enforced by callers and by companion mask/shift headers, not here.

## State And Semantics

The chunk defines immutable build-time state: symbolic names for MMIO register offsets and register-base selectors. The numeric values appear generated and monotonically organized within each hardware instance, but they are not algorithmically computed in this header.

Important state represented by the macros includes:

- Dual-buffer RAM state for OGAM and 1D LUT programming, visible through repeated `RAMA_*` and `RAMB_*` region/control/offset macro families.
- LUT index/data programming windows, visible in `*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`, `*_3DLUT_INDEX`, `*_3DLUT_DATA`, and `*_3DLUT_READ_WRITE_CONTROL`.
- Color-matrix state, visible in gamut-remap and OCSC coefficient pair registers such as `C11_C12`, `C13_C14`, through `C33_C34`.
- Power-management state for MCM memory through `MPCC_MCM_MEM_PWR_CTRL`.
- ABM state for backlight level, current/target backlight, gain, histogram measurement, and lock coordination.
- OPP pipe state for DPG test output, FMT clamp/bit-depth/dither/420/422 settings, OPPBUF parameters, pipe control, and CRC result capture.

The `_BASE_IDX` values are part of the state contract. A correct register offset with the wrong base index would target the wrong register aperture in the generated AMD access model.

## Dependencies

Visible dependencies are mostly structural:

- Register bitfield names, masks, and shifts are not present here. Code using these offsets normally depends on companion headers in the same generated register family, such as DCN 3.2.0 mask/shift definitions.
- Consumers depend on AMDGPU/DC display register access macros that combine `reg...` offsets with `reg..._BASE_IDX` selectors.
- The source is part of the Linux AMDGPU DRM display stack under `drivers/gpu/drm/amd`; practical users are DCN 3.2 display-color, MPC, OPP, ABM, and diagnostic/CRC programming paths.
- The register map depends on the hardware specification or generator that emitted `dcn_3_2_0_offset.h`. That generator and spec are not visible in this chunk.

There are no local includes, type dependencies, or function dependencies inside the requested range.

## Risks

- The chunk starts and ends in the middle of logical register blocks. Line 5162 is only the `_BASE_IDX` for `regMPCC_OGAM1_MPCC_OGAM_CONTROL`, whose address macro is just before the range; line 7655 is `regFMT2_FMT_CLAMP_COMPONENT_B`, whose `_BASE_IDX` and remaining FMT2 macros are outside the range. A merged report must account for these split pairs.
- Macro pairs must remain synchronized. Dropping, duplicating, or renaming a `_BASE_IDX` macro can break generated register-list initializers even if the address macro remains correct.
- Base-index mismatches are high-impact and hard to detect by syntax checks. This chunk mixes `BASE_IDX 3` MPC-side definitions with `BASE_IDX 2` OPP-side definitions.
- The repeated generated patterns are vulnerable to copy/paste or generator drift across instances. `MPCC_OGAM2` and `MPCC_OGAM3`, `MPCC_MCM0` through `MPCC_MCM3`, `ABM0` through `ABM3`, and OPP pipe instances intentionally repeat with shifted base addresses; any single out-of-pattern offset can map a driver write to the wrong hardware register.
- Data-window registers such as LUT index/data and CRC result registers require caller-side ordering. This header cannot prevent stale reads, partial LUT updates, or wrong bank selection.
- No compile-time validation in this chunk verifies that offsets match hardware, that all instance blocks have the same register count, or that comments' base addresses match the generated numeric offsets.

## Unresolved Cross-Chunk References

- The beginning of `dcn_dc_mpc_mpcc_ogam1_dispdec` is in the previous chunk. Specifically, `regMPCC_OGAM1_MPCC_OGAM_CONTROL` precedes line 5162 while its `_BASE_IDX` is inside this chunk.
- The earlier `MPCC_OGAM0` block is outside this chunk and is needed to compare all OGAM instances 0 through 3.
- The `regFMT2_FMT_CLAMP_COMPONENT_B_BASE_IDX` macro and the rest of `dcn_dc_opp_fmt2_dispdec`, plus later OPPBUF2/OPP_PIPE2/CRC2 and higher OPP instances if present, are in the following chunk.
- Bitfield mask/shift semantics for all registers named here must be researched in companion generated headers, not in this offset-only chunk.
- Actual runtime programming order and feature ownership must be resolved from AMD DC source files that consume these macros.
