# Chunk Research: chunk_d1385bad47b6_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 5120-7582

## Scope

This chunk is a middle slice of the generated AMD DCN 4.1.0 register-offset header. It defines preprocessor constants for register offsets and matching `*_BASE_IDX` selectors. The range contains no executable C, function bodies, structs, enums, or inline helpers.

The slice starts inside the `regCM3_CM_GAMCOR_*` color-management gamma-correction block, continues through DPP top instance 3, MPC MPCC blend/composition blocks, MPC config registers, MPCC output gamma blocks 0-3, and most of MPCC MCM blocks 0-3. It ends in the middle of the `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_*` matrix coefficient sequence.

## APIs And Data Defined

- The public API surface is the macro namespace exported by this generated header. Each hardware register normally has two macros: `reg...` for the offset and `reg..._BASE_IDX` for the base-address segment index.
- In this requested range there are 2,407 `#define` lines: 1,204 register-offset macros and 1,203 matching base-index macros. The one-count difference is because line 7582 defines `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_C31_C32_A`, while its `_BASE_IDX` partner is on the next line outside the chunk.
- `regCM3_*` definitions at the beginning finish part of a CM3 color-management block using base index `2`. Visible registers include `CM_GAMCOR_LUT_DATA`, `CM_GAMCOR_LUT_CONTROL`, RAM A/B gamma-correction control, start/slope/base/end/offset, region registers 0-33, HDR multiplier, memory power status, dealpha, coefficient format, and test/debug index/data registers.
- `regDPP_TOP3_*` covers DPP top instance 3 at address block `dcn_dcec_dpp3_dispdec_dpp_top_dispdec`, base address `0x1104`, base index `2`. It exposes DPP control, soft reset, CRC value/control, and host read control offsets.
- `regMPCC0_*` through `regMPCC3_*` define four repeated MPCC composition instances at base addresses `0x0`, `0x54`, `0xa8`, and `0xfc`, with base index `3`. Each instance exposes top/bottom mux selection, OPP ID, control, state-machine control, update-lock selection, top/bottom gain, alpha multiplier, background color, output color, status, memory power control, and debug register offsets.
- `regMPC_*`, `regCFG_*`, `regADR_*`, `regCUR_*`, and `regHUBP*_*` definitions under the MPC config address block expose global MPC and muxing controls: output muxing, clock gating, underflow/status flags, cursor multiplexer registers, pipeline and debug controls, test/debug index/data, 3D LUT muxing, CGTT status, MPCC status/query debug registers, HUBP status for instances 0-3, and MPC memory power controls.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*` define four repeated output-gamma blocks at base addresses `0x0`, `0x178`, `0x2f0`, and `0x468`, base index `3`. Each block includes OGAM control, LUT index/data/control, RAM A/B start/slope/base/end/offset/region registers, memory power controls, and optional 3D LUT fast-load select/status registers.
- `regMPCC_MCM0_*` through most of `regMPCC_MCM3_*` define MPCC matrix/color-management blocks at base addresses `0x0`, `0x2c0`, `0x580`, and `0x840`, base index `3`. Visible fields include MPC mode and enable, pre/post color-space-conversion coefficients for matrices A and B, bias and scale registers, 1D LUT RAM A/B programming registers, first and second gamut-remap coefficient matrices, memory power control, and 3D LUT fast-load control.

## Control Flow

There is no runtime control flow in this chunk. The control behavior is indirect and compile-time:

1. DCN 4.1.0 display driver code includes this offset header with the matching mask/shift header.
2. Register-list macros paste symbolic names into `reg...` and `reg..._BASE_IDX` tokens.
3. Register access helpers combine the offset with a base segment selected by the base index, then use the resulting MMIO address for read, write, update, polling, or table initialization.
4. Higher-level display paths use those register tables to program color management, output gamma, MPCC blending, output muxing, cursor routing, memory power state, and debug/status reads.

Because the chunk is data-only, a change here does not introduce branches or calls. It can still change driver behavior by redirecting later MMIO operations to the wrong register or segment.

## State And Data Effects

- The macros themselves have no mutable state and perform no reads or writes.
- The constants represent hardware MMIO address data. Consumers use them to affect DCN display state, including gamma-correction LUT contents, DPP instance 3 control/reset/CRC state, MPCC composition configuration, MPC mux selection, output gamma RAMs, MCM color matrices, 1D LUTs, 3D LUT fast-load controls, cursor muxing, underflow/status registers, and memory power controls.
- The `*_BASE_IDX` values are part of the address calculation contract. In this chunk, DPP/CM3-related registers use base index `2`, while MPC/MPCC/OGAM/MCM-related registers use base index `3`.
- The repeated instance blocks encode hardware stride and instance mapping through distinct macro names and offsets. For example, MPCC instances stride by `0x54`, MPCC OGAM instances by `0x178`, and MPCC MCM instances by `0x2c0`.
- The register order mirrors generated hardware block layout. Consumers usually depend on names rather than order, but order helps detect missing pairs and truncated chunk boundaries.

## Dependencies

- This header depends on the generated ASIC register-map source for DCN 4.1.0; the authoritative semantics of each register are not encoded in this offset-only file.
- Field meanings require the matching DCN 4.1.0 mask/shift header, expected to live beside this file as `dcn_4_1_0_sh_mask.h`.
- Runtime access depends on AMDGPU display register helpers and generated register-list macros that token-paste `reg...` and `reg..._BASE_IDX` names into address tables.
- Absolute MMIO addresses require external base-address tables or macros for base index `2` and base index `3`; this chunk only supplies per-block offsets and selector indexes.
- The visible register families are consumed by DCN display components responsible for color management, DPP top programming, MPC/MPCC composition, output gamma, MCM gamut remap, cursor muxing, and debug/status collection.

## Risks And Invariants

- The main invariant is exact fidelity to the generated DCN 4.1.0 register map. A single wrong numeric offset or base index can silently make the driver program the wrong MMIO register.
- Offset macros and `*_BASE_IDX` macros must remain paired. This chunk begins after earlier `regCM3_CM_GAMCOR_CONTROL` and `regCM3_CM_GAMCOR_LUT_INDEX` definitions and ends before one required `_BASE_IDX`, so whole-file validation must account for cross-chunk continuation.
- Token-pasting consumers require exact macro names. Renaming, changing instance numbers, or changing suffix order can cause compile failures or incorrect table entries even when values look plausible.
- Repeated MPCC, OGAM, and MCM instance blocks are highly regular. Copy/paste or generation drift between instances may compile cleanly while targeting the wrong instance, especially around stride boundaries such as `0x54`, `0x178`, and `0x2c0`.
- Base index `2` versus `3` is a critical address-space distinction in this chunk. Accidentally carrying one block's base index into another block would preserve local offset shape but change the absolute register address.
- The macro namespace mixes prefixes such as `regMPCC_MCM*` and `regMPCC_MCM*_MPC_MCM_*`. The difference appears intentional and should not be normalized without checking generated source data.
- Some status/debug and power-control registers can affect hardware sequencing when consumed incorrectly. Offset mistakes in memory power or fast-load registers can cause display bring-up, color-programming, or diagnostics failures.

## Unresolved Cross-Chunk References

- Lines before 5120 contain the start of the CM3 color-management block, including nearby post-CSC, bias, `CM_GAMCOR_CONTROL`, and `CM_GAMCOR_LUT_INDEX` macros. This chunk only sees the continuation from `CM_GAMCOR_LUT_DATA` onward.
- Lines after 7582 contain the missing `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_C31_C32_A_BASE_IDX`, the rest of the MCM3 second gamut-remap matrix B coefficients, and later DCN 4.1.0 register blocks.
- The matching mask/shift definitions are outside this chunk, so field-level behavior and legal bit values cannot be verified here.
- The C source files that build register tables and invoke MMIO helpers are outside this chunk; this report infers consumers from macro naming and standard AMD display register-header usage.
- The hardware-generation inputs that explain gaps, aliases, and instance strides are not visible in this chunk.
