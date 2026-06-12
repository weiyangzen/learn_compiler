# Chunk Research: chunk_d86e5188bbe0_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 9819-12330

## Scope

This chunk is a generated AMD DCN 3.0.2 register field shift/mask header slice. It contains preprocessor constants only: no functions, types, storage definitions, or executable statements. The visible range contributes 2,107 `#define` macros, split into 1,056 `__SHIFT` constants and 1,051 `_MASK` constants.

The chunk starts inside the `HUBP1_DCSURF_ADDR_CONFIG` register field group, with the `NUM_PIPES` mask and all shifts for that register located before the requested range. It ends inside the `HUBPRET3_HUBPRET_MEM_PWR_CTRL` group, before the remaining masks for that register and subsequent `HUBPRET3` groups.

## APIs And Data Defined

The "API" provided here is a C preprocessor register-field namespace. Each macro follows the generated form:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset of a field.
- `<REGISTER>__<FIELD>_MASK` for the field mask in the 32-bit MMIO register value.

Visible address blocks and register families are:

- Tail of `dce_dc_dcbubp1_dispdec_hubp_dispdec`: `HUBP1_DCSURF_*`, `HUBP1_DCHUBP_*`, `HUBP1_HUBP_CLK_CNTL`, `HUBP1_DCHUBP_VMPG_CONFIG`, and HUBP DCFCLK/DPPCLK measurement-window controls.
- `dce_dc_dcbubp1_dispdec_hubpreq_dispdec`: `HUBPREQ1_*` surface pitch/address/meta-address, surface control, flip control, surface-in-use, expansion mode, TTU/QoS, DMDATA VM control, VM aperture/TLB, blanking, prefetch, vblank/flip/nominal delivery timing, cursor request settings, and HUBPREQ memory power fields.
- `dce_dc_dcbubp1_dispdec_hubpret_dispdec`: `HUBPRET1_*` retiming/control, DET/DMROB/PIXCDC memory power, read-line control/status, and interrupt fields.
- `dce_dc_dcbubp1_dispdec_cursor0_dispdec`: `CURSOR0_1_*` cursor control, address, size, position, hot spot, stereo, destination offset, memory power, and DMDATA fields.
- `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON7_*` performance counter/control/state/current-value fields.
- Equivalent complete `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON8` macro families for pipe/instance 2.
- Equivalent `HUBP3` and `HUBPREQ3` macro families for pipe/instance 3, plus the start of `HUBPRET3`.

The constants encode fields for several major display-pipe responsibilities: surface format, tiling, viewport, request sizing, hubp enable/blank/reset/underflow status, VM/TLB behavior, secure/TMZ and DCC surface attributes, flip scheduling, TTU/QoS timing, cursor programming, dynamic metadata, memory power gating, line interrupts, and perfmon counting.

## Control Flow

There is no direct control flow in this range. The macros affect runtime behavior only after inclusion by DCN 3.0.2 display code.

`sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header alongside `dcn_3_0_2_offset.h`. That resource file builds `hubp_shift` and `hubp_mask` tables with `HUBP_MASK_SH_LIST_DCN30(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN30(_MASK)`, then passes those tables into `hubp3_construct()`.

Runtime code in the HUBP implementations uses register helpers such as `REG_UPDATE`, `REG_UPDATE_2`, `REG_UPDATE_4`, `REG_UPDATE_8`, `REG_GET`, `REG_READ`, and `REG_WAIT`. Those helpers combine:

- register offsets from the matching offset header and resource register lists,
- shift/mask values generated from this header,
- field names from shared `HUBP_MASK_SH_LIST_*` macros,
- caller-supplied state such as plane address, tiling, DCC/TMZ state, cursor metadata, VM aperture settings, and timing/QoS parameters.

Although this chunk shows instance-specific names such as `HUBP1_*`, `HUBPREQ2_*`, or `CURSOR0_2_*`, DCN302's common mask/shift structs are populated from instance-0 field names because the shift/mask layout is expected to be identical across pipe instances. The per-instance macros remain part of the generated public header surface and can be used by other direct register code or diagnostics.

## State And Data Effects

The chunk itself has no storage and mutates no state. Its constants indirectly control MMIO state when consumed by register helper macros.

Important state surfaces represented in this range include:

- HUBP pipe state: blanking, disable/reset, VTG selection, no-outstanding-request status, timeout/underflow status and clear bits, clock gating status, and VM-page configuration.
- Surface state: pixel format, tiling mode, viewport geometry, pitch, primary/secondary luma and chroma base addresses, meta-surface addresses, in-use and earliest-in-use addresses, DCC enable/independent-block fields, and TMZ secure-surface bits.
- Flip/update state: flip type, stereosync behavior, immediate flip, pending status, flip interrupt mask/clear/ack/status, master update lock, GSL, and triple-buffer enable.
- VM and request scheduling state: VMID, system aperture low/high addresses, L1 TLB enable/access mode, DMDATA VM fault/underflow/late/done status, vblank/flip/nominal PTE/meta/VM timing, prefetch ratios, per-line delivery, TTU/QoS watermarks, and DRQ/PRQ/MRQ/CRQ expansion modes.
- Cursor state: enable/mode/pitch/size/position/hot spot/stereo, cursor surface address, cursor memory power, and DMDATA address/control/QoS/status/software-data fields.
- HUBPRET state: DET buffer base, pixel crossbar source selection, 3-to-2 pack disable, DET/DMROB/PIXCDC memory power control/status, read-line windows, and pipe read-line/vblank interrupts.
- Perfmon state: counter event selection, increment/run/interrupt modes, high/low counter values, state, current-value components, and read selectors for `DC_PERFMON7` and `DC_PERFMON8`.

Because these are bit layout constants, the main side effect of an incorrect value is wrong register programming rather than a local C failure. For example, a bad `DCSURF_SURFACE_CONTROL` field mask could program the wrong DCC/TMZ bit; a bad `DCHUBP_CNTL` shift could wait on or clear the wrong hubp status bit.

## Dependencies

- The header is protected by `_dcn_3_0_2_SH_MASK_HEADER` and is paired with `dcn_3_0_2_offset.h`, which supplies the MMIO register addresses/base indices.
- `dcn302_resource.c` includes this file and builds `struct dcn_hubp2_shift` and `struct dcn_hubp2_mask` initializers from shared HUBP mask/shift list macros.
- The shared list macros are defined under `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/`, especially `dcn10_hubp.h`, `dcn20_hubp.h`, `dcn21_hubp.h`, and `dcn30_hubp.h`. They depend on exact token concatenation through `HUBP_SF(reg_name, field_name, post_fix)`.
- Runtime consumers are the DC HUBP implementations, including `dcn10_hubp.c`, `dcn20_hubp.c`, and `dcn30_hubp.c`, which call register helper macros from `reg_helper.h`.
- Semantic inputs come from broader display-core structures: plane format/tiling/address data, cursor state, VM aperture parameters, DCC metadata, timing generator selection, and QoS/watermark calculations.

## Risks And Invariants

- The range is not syntactically or semantically standalone at its boundaries. It begins after part of `HUBP1_DCSURF_ADDR_CONFIG` and ends before the rest of `HUBPRET3_HUBPRET_MEM_PWR_CTRL`.
- Shift/mask pairs must remain consistent: each mask must match the bit width and position implied by its corresponding shift. The C compiler will not validate that relationship.
- Instance families should remain layout-compatible where shared DCN30 code uses instance-0 masks/shifts for all HUBP instances. Divergence between `HUBP0`, `HUBP1`, `HUBP2`, and `HUBP3` field positions would break that assumption unless resource construction is changed.
- Token names are an ABI between generated ASIC headers and shared display code. Renaming a macro, even without changing its value, can break `HUBP_SF()` token concatenation in resource initializers.
- Several fields are status or write-one-to-clear style controls, such as underflow clear, timeout clear, flip interrupt clear, DMDATA fault clear, and HUBPRET interrupt clear. Incorrect masks can clear or poll unrelated hardware status.
- Address fields are split into low/high registers and luma/chroma/meta primary/secondary variants. Mixing a `_C`, `_HIGH`, or meta macro with the wrong register can silently program an invalid surface address.
- Perfmon macro families are repeated by instance number (`DC_PERFMON7`, `DC_PERFMON8` here). Their counter-control masks must align with the matching offset-header register selection for diagnostics and profiling to read meaningful values.
- Numeric literals use `L` suffixes and 32-bit masks. Mechanical conversion should preserve unsigned bit patterns, especially masks using high bits such as `0x80000000L`, `0xE0000000L`, or `0xFF000000L`.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `HUBP1_DCSURF_ADDR_CONFIG`, earlier `HUBP1` groups, and likely the complete `HUBP0`/`HUBPREQ0`/`HUBPRET0`/`CURSOR0_0` definitions that DCN302 resource code uses for common shift/mask tables.
- The following chunk contains the rest of `HUBPRET3_HUBPRET_MEM_PWR_CTRL`, later `HUBPRET3` groups, and likely subsequent pipe instances.
- Register addresses and base indices are outside this file in `dcn_3_0_2_offset.h`; this chunk only names bit positions within those registers.
- The shared `HUBP_MASK_SH_LIST_DCN30` macro uses a selected subset of fields. Some visible generated fields may be unused by normal DCN302 HUBP construction but remain available for lower-level access or future/debug code.
- Hardware field semantics, allowed enum values, reset values, and write timing requirements are not documented in this generated mask file. They must be inferred from display-core programming code, ASIC documentation, or the generator source.
