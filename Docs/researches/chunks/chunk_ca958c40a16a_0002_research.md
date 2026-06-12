# Chunk Research: chunk_ca958c40a16a_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`  
Lines: 2630-5161

## Scope

This chunk is a generated DCN 3.2.0 ASIC register-offset header slice. It contains preprocessor register address macros and matching `_BASE_IDX` macros only; there are no C functions, structs, enums, inline helpers, or executable control flow.

The slice defines 2,392 macros total:

- 1,196 `reg...` register-offset macros.
- 1,196 `reg..._BASE_IDX` selector macros.

Every register macro in this chunk is followed by a paired `_BASE_IDX` macro. The values are literal register offsets such as `0x079d`; `_BASE_IDX` values are either `2` for DCBUBP/HUBP-related blocks or `3` for DPP/MPC-related blocks.

## Address Blocks And Register Families

The chunk is organized by generated `// addressBlock:` and `// base address:` comments. The major covered hardware regions are:

- DCBUBP pipe 2 at base `0x6e0`: HUBP2, HUBPREQ2, HUBPRET2, and CURSOR0_2.
- DCBUBP pipe 3 at base `0xa50`: HUBP3, HUBPREQ3, HUBPRET3, and CURSOR0_3.
- DPP instances 0-3 at bases `0x0`, `0x5ac`, `0xb58`, and `0x1104`: CNVC config, CNVC cursor, DSCL scaler, CM color-management/gamma, and DPP top.
- MPC/MPCC blocks under base index `3`: MPCC0-3, global MPC config, MPCC OGAM0, and the first macro of MPCC OGAM1.

Block inventory visible in this range:

| Lines | Address block | Base | Register macros |
| --- | --- | ---: | ---: |
| 2630-2638 | trailing previous `dcn_dc_dcbubp1_dispdec_cursor0_dispdec` content | previous chunk | 4 |
| 2641-2690 | `dcn_dc_dcbubp2_dispdec_hubp_dispdec` | `0x6e0` | 23 |
| 2691-2864 | `dcn_dc_dcbubp2_dispdec_hubpreq_dispdec` | `0x6e0` | 85 |
| 2865-2888 | `dcn_dc_dcbubp2_dispdec_hubpret_dispdec` | `0x6e0` | 10 |
| 2889-2926 | `dcn_dc_dcbubp2_dispdec_cursor0_dispdec` | `0x6e0` | 17 |
| 2927-2976 | `dcn_dc_dcbubp3_dispdec_hubp_dispdec` | `0xa50` | 23 |
| 2977-3150 | `dcn_dc_dcbubp3_dispdec_hubpreq_dispdec` | `0xa50` | 85 |
| 3151-3174 | `dcn_dc_dcbubp3_dispdec_hubpret_dispdec` | `0xa50` | 10 |
| 3175-3212 | `dcn_dc_dcbubp3_dispdec_cursor0_dispdec` | `0xa50` | 17 |
| 3213-3278 | `dcn_dc_dpp0_dispdec_cnvc_cfg_dispdec` | `0x0` | 31 |
| 3279-3290 | `dcn_dc_dpp0_dispdec_cnvc_cur_dispdec` | `0x0` | 4 |
| 3291-3362 | `dcn_dc_dpp0_dispdec_dscl_dispdec` | `0x0` | 34 |
| 3363-3586 | `dcn_dc_dpp0_dispdec_cm_dispdec` | `0x0` | 110 |
| 3587-3602 | `dcn_dc_dpp0_dispdec_dpp_top_dispdec` | `0x0` | 6 |
| 3603-3668 | `dcn_dc_dpp1_dispdec_cnvc_cfg_dispdec` | `0x5ac` | 31 |
| 3669-3680 | `dcn_dc_dpp1_dispdec_cnvc_cur_dispdec` | `0x5ac` | 4 |
| 3681-3752 | `dcn_dc_dpp1_dispdec_dscl_dispdec` | `0x5ac` | 34 |
| 3753-3976 | `dcn_dc_dpp1_dispdec_cm_dispdec` | `0x5ac` | 110 |
| 3977-3992 | `dcn_dc_dpp1_dispdec_dpp_top_dispdec` | `0x5ac` | 6 |
| 3993-4058 | `dcn_dc_dpp2_dispdec_cnvc_cfg_dispdec` | `0xb58` | 31 |
| 4059-4070 | `dcn_dc_dpp2_dispdec_cnvc_cur_dispdec` | `0xb58` | 4 |
| 4071-4142 | `dcn_dc_dpp2_dispdec_dscl_dispdec` | `0xb58` | 34 |
| 4143-4366 | `dcn_dc_dpp2_dispdec_cm_dispdec` | `0xb58` | 110 |
| 4367-4382 | `dcn_dc_dpp2_dispdec_dpp_top_dispdec` | `0xb58` | 6 |
| 4383-4448 | `dcn_dc_dpp3_dispdec_cnvc_cfg_dispdec` | `0x1104` | 31 |
| 4449-4460 | `dcn_dc_dpp3_dispdec_cnvc_cur_dispdec` | `0x1104` | 4 |
| 4461-4532 | `dcn_dc_dpp3_dispdec_dscl_dispdec` | `0x1104` | 34 |
| 4533-4756 | `dcn_dc_dpp3_dispdec_cm_dispdec` | `0x1104` | 110 |
| 4757-4772 | `dcn_dc_dpp3_dispdec_dpp_top_dispdec` | `0x1104` | 6 |
| 4773-4806 | `dcn_dc_mpc_mpcc0_dispdec` | `0x0` | 15 |
| 4807-4840 | `dcn_dc_mpc_mpcc1_dispdec` | `0x54` | 15 |
| 4841-4874 | `dcn_dc_mpc_mpcc2_dispdec` | `0xa8` | 15 |
| 4875-4908 | `dcn_dc_mpc_mpcc3_dispdec` | `0xfc` | 15 |
| 4909-4978 | `dcn_dc_mpc_mpc_cfg_dispdec` | `0x0` | 33 |
| 4979-5158 | `dcn_dc_mpc_mpcc_ogam0_dispdec` | `0x0` | 88 |
| 5159-5161 | `dcn_dc_mpc_mpcc_ogam1_dispdec` | `0x178` | 1 |

## APIs And Macro Surface

The "API" exported by this chunk is the macro namespace consumed by AMD DCN register-list builders and MMIO access wrappers elsewhere in the DRM driver. Each macro gives a register's offset within its MMIO base-index domain; the paired `_BASE_IDX` macro selects the relevant base table.

Representative macro patterns:

- HUBP pipe registers: `regHUBP2_DCSURF_SURFACE_CONFIG`, `regHUBP2_DCHUBP_CNTL`, `regHUBP3_HUBP_MALL_STATUS`.
- HUBPREQ request/path registers: `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regHUBPREQ2_DCN_VM_MX_L1_TLB_CNTL`, `regHUBPREQ3_PREFETCH_SETTINGS`.
- HUBPRET timing/read-line registers: `regHUBPRET2_HUBPRET_CONTROL`, `regHUBPRET3_HUBPRET_READ_LINE_STATUS`.
- Cursor and DM data registers for cursor instances 1-3: `regCURSOR0_1_DMDATA_QOS_CNTL`, `regCURSOR0_2_CURSOR_CONTROL`, `regCURSOR0_3_DMDATA_SW_DATA`.
- DPP color/conversion/scaler registers: `regCNVC_CFGn_*`, `regCNVC_CURn_*`, `regDSCLn_*`, `regCMn_*`, and `regDPP_TOPn_*` for instances `0..3`.
- MPC composition registers: `regMPCCn_MPCC_*`, global `regMPC_*`, update-lock aliases such as `regADR_CFG_CUR_VUPDATE_LOCK_SET0`, and OGAM/gamut-remap registers such as `regMPCC_OGAM0_MPCC_OGAM_CONTROL`.

No macros in this chunk compute values or compose addresses directly. Composition is expected to happen in downstream code that combines `reg...` offsets with `_BASE_IDX` base selectors and bitfield masks from sibling headers.

## Control Flow

There is no runtime control flow. The only effective control is C preprocessor substitution:

1. A downstream source includes this header, directly or indirectly.
2. Register-list macros or table initializers reference `reg...` and `reg..._BASE_IDX` names.
3. The compiler replaces each name with the literal offset/base-index integer.
4. Runtime driver code performs MMIO access through separate register access helpers.

Ordering in this file still matters for humans and generated-registry consistency: address blocks appear in hardware-instance order, and repeated instance blocks use stable naming and offset strides.

## State Represented

This chunk does not own mutable software state. It describes hardware state locations:

- HUBP/HUBPREQ surface state: surface config, tiling, viewport dimensions, primary/secondary addresses, meta-surface addresses, surface control, flip control, in-use/earliest-in-use addresses, VM aperture/TLB controls, destination dimensions, prefetch, vblank/flip/nominal watermarks, per-state/control/status, and cursor settings.
- HUBPRET state: prefetch/read-line control, memory power control/status, interrupt, line value, and line status.
- Cursor state: cursor control, surface address, size, position, hot spot, stereo control, destination offset, memory power state, and DM data command/status/SW access.
- DPP state: CNVC pixel format, fixed-point bias/scale, color key, pre-CSC matrices, pre-degamma/realpha; cursor color/scale; DSCL filter coefficients, mode, taps, scale ratios, initial phases, overscan, output timing, line-buffer state, memory power; CM post-CSC, gamut-remap, bias, gamma correction RAM A/B segments, HDR multiplier, memory power, dealpha, and debug access; DPP top control/reset/CRC/host-read.
- MPC state: MPCC top/bottom selection, OPP ID, control/state-machine/update-lock, gain/background/memory-power/status; global MPC clock/reset/CRC/bypass/host-read/pending-status/update-lock/DWB mux; MPCC OGAM LUT/RAM/gamut-remap state.

## Dependencies

Direct compile-time dependencies:

- Header guard `_dcn_3_2_0_OFFSET_HEADER`, opened earlier in the file.
- C preprocessor availability; all content is `#define` plus comments.
- Consumers must use the exact generated macro names.

Likely sibling dependencies outside this chunk:

- Bit mask/shift headers for the same DCN 3.2.0 registers, typically used with these offset macros to access fields.
- DCN register-list construction macros that expect a paired `regFOO` and `regFOO_BASE_IDX` naming convention.
- Display driver register access helpers that interpret `_BASE_IDX` values `2` and `3`.
- Earlier and later chunks of this same header for complete instance coverage.

The same macro families appear in other ASIC-version offset headers, so version-specific consumers must include the matching DCN 3.2.0 header and not mix offsets from another generation.

## Risks And Invariants

- The file is generated-style data. Manual edits carry high risk because a wrong literal offset or `_BASE_IDX` silently redirects MMIO reads/writes to the wrong hardware register.
- The chunk starts mid-address-block at line 2630 with the tail of `CURSOR0_1` DM data macros from the preceding block. Any merged report must recover the missing `CURSOR0_1` block header and earlier cursor macros from the previous chunk.
- The chunk ends at line 5161 immediately after `regMPCC_OGAM1_MPCC_OGAM_CONTROL`; the rest of OGAM1 is in the next chunk. Treating this chunk alone as full OGAM1 coverage would be incorrect.
- Repeated instance blocks must stay structurally aligned. HUBP2 and HUBP3 blocks have the same 23-register shape; HUBPREQ2 and HUBPREQ3 have the same 85-register shape; DPP0-3 repeat CNVC/CUR/DSCL/CM/TOP shapes. If any generated offset or count differs, downstream instance indexing may break.
- `_BASE_IDX` values are part of the ABI between generated headers and access helpers. The DCBUBP/HUBP families in this slice use base index `2`, while DPP/MPC families use base index `3`; confusing these domains would produce valid-looking macros with invalid address resolution.
- Several hardware function groups expose indirect RAM/LUT access registers (`*_LUT_INDEX`, `*_LUT_DATA`, `*_REGION_*`, `*_COEF_RAM_*`). Consumers may depend on exact ordering for table programming sequences, although this header itself does not encode those sequences.
- Register names such as `ADR_CFG_CUR_VUPDATE_LOCK_SETn`, `CFG_VUPDATE_LOCK_SETn`, and `CUR_VUPDATE_LOCK_SETn` are global MPC update-lock selectors rather than MPCC-instance names; they should not be grouped mechanically under one `regMPC_` prefix only.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `dcn_dc_dcbubp1_dispdec_cursor0_dispdec` and the missing header/base comments for the `CURSOR0_1_DMDATA_*` tail visible at lines 2630-2638.
- Earlier chunks: likely define DCCG, OPP, DIO, DWB, DCBUBP0/1 HUBP/HUBPREQ/HUBPRET, and DPP/MPC families that precede line 2630. Those are needed to confirm full DCN 3.2.0 instance coverage.
- Next chunk: continues `dcn_dc_mpc_mpcc_ogam1_dispdec` after line 5161 and likely provides OGAM1 RAM/LUT/gamut-remap peers corresponding to the complete OGAM0 block in this slice.
- Sibling mask/shift headers are required to understand field-level semantics for each register; this offset chunk only names register locations.
- Downstream users are not identified in this chunk. They are expected to be DCN 3.2.0 register-table and access code that references these macros by exact name.
