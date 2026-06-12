# Chunk Research: chunk_0a07e822ea68_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Line range: 2629-5160

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 register-offset header. It defines C preprocessor constants for display-core register offsets and their companion `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. It starts at the `regCURSOR0_1_DMDATA_CNTL_BASE_IDX` line, which is the base-index partner for a cursor macro whose offset appears just before this chunk. It then covers HUBP/HUBPREQ/HUBPRET/cursor instance blocks for HUBP2 and HUBP3, DPP0 through DPP3 blocks, MPC/MPCC blocks, a full MPCC OGAM0 block, and ends at the first offset macro of the MPCC OGAM1 block.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named with the `reg` prefix.
- `reg<REGISTER>` constants hold generated register offsets, for example `regHUBP2_DCSURF_SURFACE_CONFIG 0x079d`, `regCNVC_SURFACE0_PIXEL_FORMAT 0x01e4`, and `regMPCC0_MPCC_CONTROL 0x0000`.
- `reg<REGISTER>_BASE_IDX` constants select the generated base segment used by register-address construction macros. In this chunk, most DC display/HUBP/DPP macros use base index `2`; MPC/MPCC/OGAM macros use base index `3`.
- Lines 2629-5160 contain 2,392 `#define` directives: 1,196 offset-style macros and 1,196 visible `*_BASE_IDX` macros. The balanced count is chunk-local only; the first line is a base-index partner for a previous-chunk offset, and the last line is an offset whose base-index partner is in the next chunk.
- Visible offset values range from `0x0000` through `0x11cf`, with each address block carrying its own base-address comment and base-index namespace.

Major visible register families include:

- Cursor tail from the previous HUBP1 cursor block: `regCURSOR0_1_DMDATA_*` base index and QOS/status/software-data registers.
- HUBP2 and HUBP3: `DCSURF_*` surface format, tiling, primary/secondary viewport geometry, request sizing, HUBP clock/control/debug, MALL/sub-viewport state, and measurement/status registers.
- HUBPREQ2 and HUBPREQ3: surface pitches, VMID settings, primary/secondary luma/chroma surface addresses, metadata addresses, flip controls, surface-in-use and earliest-in-use state, TTU/QoS controls, VM aperture/TLB controls, blank/destination/prefetch/vblank/flip/nominal/per-line delivery parameters, cursor parameters, swath timing, FLIP TTU, DMDATA addresses and status, cursor surface addresses, and VREADY/status controls.
- HUBPRET2 and HUBPRET3: DCC control, detile control, cursor settings, CRC controls, and returned address/surface values.
- Cursor0 instance blocks for pipes 2 and 3: cursor control, position, hotspot, color entries, size, surface address, pitch, line-control, destination offset, memory power controls, and DMDATA programming registers.
- DPP0 through DPP3: CNVC surface/pixel/alpha/gamut configuration, cursor CNVC state, DSCL scaler/tap/viewport/recout/manual-ratio/filter-coefficient registers, color management blocks (`CM0`-`CM3`) with degamma, gamut remap, regamma LUT, 3D LUT, shaper LUT, bias/scale, and output CSC controls, plus DPP top-level power/clock/control/status registers.
- MPC/MPCC: MPCC0 through MPCC3 control, status, alpha/multiplier, background color, top/bottom gain, output-size, overlap, memory power, read-mux, and status registers; shared MPC configuration, output muxes, debug/clock/power/reset controls, CRC/result/status registers, lock controls, and DWB mux selection.
- MPCC OGAM0: output gamma control, LUT index/data/control, RAM A/B start/slope/base/end/offset/region registers for RGB channels, gamut remap coefficient format/mode, and gamut remap matrix coefficients for banks A and B.
- MPCC OGAM1 start: only `regMPCC_OGAM1_MPCC_OGAM_CONTROL` is visible at the final line.

## Control Flow

There is no runtime control flow in this chunk. The constants are consumed by C macro expansion in DCN 3.2.1 resource construction and lower-level display objects.

The typical consuming flow is:

1. DCN 3.2.1 code includes `dcn_3_2_1_offset.h` and `dcn_3_2_1_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helper macros in `dcn321_resource.c` combine the selected base segment with the offset, using patterns such as `BASE(reg ## reg_name ## _BASE_IDX) + reg ## reg_name` and instance-aware forms like `reg ## block ## id ## _ ## reg_name`.
4. The resulting absolute register offsets are stored in resource tables for HUBP, DPP, MPC/MPCC, cursor, color, scaler, and related hardware objects.

This chunk affects runtime behavior indirectly. A bad value here can route a later MMIO read/write/update to the wrong register while leaving the C build successful.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive MMIO addresses for hardware state.
- Hardware state reached through consumers includes plane surface and flip programming, VM/TLB and surface address state, cursor and DMDATA state, MALL/sub-viewport state, scaler coefficients and geometry, DPP color pipeline state, MPCC blending/composition state, MPC output muxing and locking, DWB muxing, and OGAM/gamut-remap LUT state.
- `*_BASE_IDX` values are part of the address contract. The same small offset can target a different register space depending on whether it is paired with base index `2` or `3`.
- Naming and instance numbering are part of the API. Token-pasting users depend on exact prefixes such as `HUBP2`, `HUBPREQ3`, `DSCL1`, `CM2`, `MPCC3`, and `MPCC_OGAM0`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes this header and the matching `dcn_3_2_1_sh_mask.h` to build DCN 3.2.1 register tables.
- The visible `BASE(...)`, `SR(...)`, `SRI(...)`, and array variants in `dcn321_resource.c` depend on these `reg...` and `reg..._BASE_IDX` symbols to calculate addresses from `ctx->dcn_reg_offsets`.
- Matching field masks and shifts are defined outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`.
- Runtime consumers include the DCN 3.2 implementations reused by DCN 3.2.1 resource creation, notably HUBP, DPP, MPC/MPCC, cursor, scaler, color-management, and display writeback construction paths.
- Absolute addresses cannot be inferred from this file alone; the per-segment base offsets come from DCN base data supplied through the display context and resource setup.

## Risks And Invariants

- Numeric fidelity is the main invariant. Changing an offset or base index can silently redirect MMIO access to a different hardware register.
- Offset macros and `*_BASE_IDX` macros must stay paired for token-pasting consumers. This range deliberately has a cross-chunk pair at both ends: the first visible macro completes `regCURSOR0_1_DMDATA_CNTL`, while the final `regMPCC_OGAM1_MPCC_OGAM_CONTROL` needs its `_BASE_IDX` from the next chunk.
- Instance prefixes encode hardware topology. Copying a register from HUBP2 to HUBP3, DPP0 to DPP1, CM1 to CM2, or MPCC0 to MPCC1 without changing both the name and offset/base context would compile but program the wrong block.
- Repeated DPP and HUBP blocks are highly regular but not interchangeable without preserving their generated base addresses and offsets.
- Base-index transitions are important. Most HUBP/DPP content in this chunk uses base index `2`, while MPC/MPCC and OGAM content uses base index `3`; validators should not flatten those spaces.
- Duplicate small offsets across different address blocks are expected because base indices and block base addresses disambiguate them.
- Manual edits are high risk because this is generated hardware-register data. Regeneration from the authoritative register database is safer than hand-adjusting individual values unless a hardware erratum explicitly requires it.

## Unresolved Cross-Chunk References

- The preceding chunk contains the offset macro for `regCURSOR0_1_DMDATA_CNTL`; this chunk starts with only its `_BASE_IDX` partner.
- The following chunk contains `regMPCC_OGAM1_MPCC_OGAM_CONTROL_BASE_IDX`, the rest of MPCC OGAM1 and later register blocks, and eventually the closing include guard.
- Field-level semantics for all visible registers require `dcn_3_2_1_sh_mask.h`, which is outside this chunk.
- The absolute segment-base values behind `ctx->dcn_reg_offsets` and `BASE(...)` are outside this header.
- Runtime behavior is implemented in the DCN 3.2/3.2.1 resource, HUBP, DPP, MPC, color, scaler, cursor, writeback, and hardware-sequencer code; this chunk only supplies register-address inputs to those paths.
- The generator or hardware register database that explains address gaps, repeated structures, and ASIC-specific differences is not visible in this chunk.
