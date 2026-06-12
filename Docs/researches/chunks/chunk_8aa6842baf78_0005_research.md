# Chunk Research: chunk_8aa6842baf78_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 9891-12405

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header slice. It contains preprocessor constants only: no functions, types, storage definitions, or executable control flow. The visible range contributes 2,107 `#define` macros: 1,055 `__SHIFT` constants and 1,052 `_MASK` constants.

The chunk starts at the complete `DC_PERFMON6_PERFMON_CNTL2` group after earlier `DC_PERFMON6` counter-control/state definitions. It then contains complete HUBP/HUBPREQ/HUBPRET/cursor/perfmon groups for pipe instances 0 and 1, complete HUBP2 and most of HUBPREQ2, and ends inside `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS` after the first three state shifts.

## APIs And Data Defined

The "API" in this range is the generated C preprocessor namespace for MMIO bit fields. Each register field is exposed as:

- `<REGISTER>__<FIELD>__SHIFT` for the field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the 32-bit field mask.

Visible address blocks are:

- Tail of the preceding DC perfmon block: `DC_PERFMON6_PERFMON_CNTL2`, `DC_PERFMON6_PERFMON_CVALUE_INT_MISC`, `DC_PERFMON6_PERFMON_CVALUE_LOW`, `DC_PERFMON6_PERFMON_HI`, and `DC_PERFMON6_PERFMON_LOW`.
- `dce_dc_dcbubp0_dispdec_hubp_dispdec`: `HUBP0_DCSURF_*`, `HUBP0_DCHUBP_*`, `HUBP0_HUBP_CLK_CNTL`, HUBPREQ debug registers, and DCFCLK/DPPCLK measurement-window controls.
- `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`: `HUBPREQ0_*` surface pitch/address/meta-address, surface control, flip, in-use, TTU/QoS, DMDATA VM, VM aperture/TLB, prefetch, vblank/flip/nominal delivery, cursor request, and HUBPREQ memory power fields.
- `dce_dc_dcbubp0_dispdec_hubpret_dispdec`: `HUBPRET0_*` retiming, DET/DMROB/PIXCDC memory power, read-line, and interrupt fields.
- `dce_dc_dcbubp0_dispdec_cursor0_dispdec`: `CURSOR0_0_*` cursor control/address/size/position/hot spot/stereo/memory-power and DMDATA fields.
- `dce_dc_dcbubp0_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON7_*` counter and monitor fields.
- Equivalent complete `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON8` families for pipe/instance 1.
- Equivalent `HUBP2` and partial `HUBPREQ2` families for pipe/instance 2, through the first three `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS` shifts.

The constants encode bit layouts for display pipe programming: surface format and tiling, primary/secondary viewport geometry, request sizing, blank/reset/status controls, VM/TLB and aperture behavior, secure TMZ/DCC surface attributes, flip scheduling, TTU/QoS timing, cursor programming, dynamic metadata, memory power gating, line/vblank interrupts, and perfmon counting.

## Control Flow

There is no direct runtime control flow in this slice. Runtime behavior appears only after display code includes this header and combines these constants with register offsets and helper macros.

Known DCN 3.1.2 consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes `dcn_3_1_2_offset.h` and this header, then initializes HUBP shift/mask tables with `HUBP_MASK_SH_LIST_DCN31(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN31(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, which includes the same generated offset and mask headers for interrupt field programming.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, which also includes the DCN 3.1.2 generated headers for DMUB-side register access.

At runtime, HUBP code calls register helpers such as `REG_UPDATE`, `REG_UPDATE_2`, `REG_UPDATE_4`, `REG_UPDATE_6`, `REG_UPDATE_8`, `REG_GET`, `REG_READ`, and `REG_WAIT`. Those helpers depend on:

- MMIO addresses from the matching `dcn_3_1_2_offset.h` register lists.
- Bit shifts and masks from this header.
- Shared field-list macros such as `HUBP_MASK_SH_LIST_DCN31`.
- Plane, cursor, VM, DCC, timing, QoS, and interrupt state supplied by display-core code.

Although this chunk exposes instance-specific names such as `HUBP1_*`, `HUBPREQ2_*`, and `CURSOR0_1_*`, the shared HUBP mask/shift initializers mainly use instance-0 token names and rely on equivalent field layout across instances. The other instance-specific macros remain part of the generated public header surface and may be used by direct register code, IRQ/DMUB paths, diagnostics, or future table construction.

## State And Data Effects

This chunk defines no storage and mutates no state by itself. Its constants indirectly affect hardware state when included by code that reads, writes, waits on, or clears MMIO fields.

Important state surfaces represented here include:

- HUBP pipe state: blank enable, no-outstanding-request status, soft reset, in-blank status, VTG selection, vready/vsync relationship, VM stop-data behavior, unbounded request mode, segment allocation error status, TTU controls, timeout status/threshold/clear/interrupt enable, underflow status/clear, clock gating, and measurement-window selection.
- Surface and viewport state: pixel format, rotation, horizontal mirror, alpha plane enable, address/tiling configuration, primary/secondary luma and chroma viewport starts/dimensions, pitch/meta pitch, primary/secondary luma/chroma addresses, meta-surface addresses, surface in-use and earliest-in-use addresses.
- Compression and security state: primary/secondary TMZ bits for luma, chroma, and metadata; DCC enable bits; DCC independent block fields for primary and secondary surfaces.
- Flip/update state: update lock, flip type, vupdate skip count, pending/status bits, stereosync mode, stereo select controls, pending delay/min-time, GSL enable/mask, triple buffer enable, and flip/flip-away interrupt mask/type/clear/occurred/status fields.
- Request scheduling state: DRQ/CRQ/MRQ/PRQ expansion modes, TTU QoS watermarks, global TTU controls, per-surface and per-cursor request delivery timing, blanking offsets, destination timing, prefetch ratio, vblank/flip/nominal PTE/meta/VM timing parameters, per-line delivery, reference-to-pixel frequency, and DRQ limit.
- VM state: VMID, DMDATA VM enable/fault/underflow/late/done/status/clear fields, VM system aperture low/high address, L1 TLB enable, system access mode, unmapped aperture access, and advanced driver model enable.
- Cursor and DMDATA state: cursor enable/mode/request mode/pitch/size/position/hot spot/stereo/destination offset, cursor TMZ, cursor memory power, DMDATA addresses, update/repeat/mode/size controls, QoS controls, status/underflow clear, and software DMDATA control/data.
- HUBPRET state: DET buffer base address, 3-to-2 pack disable, pixel crossbar source selects, spare bits, DET/DMROB/PIXCDC memory power controls/status, read-line controls/values/status, and line/vblank interrupt mask/type/clear/occurred/status fields.
- Perfmon state: counter event selection, increment source/mode, interrupt selection/status/ack, threshold values, counter state selectors, monitor state/report count/count-off interrupt controls, current value high/low, high/low counter read values, and read selector fields.

Because these are bit layout constants, incorrect values generally cause wrong hardware programming rather than local C type errors. For example, a bad `DCSURF_SURFACE_CONTROL` mask could program an unrelated DCC/TMZ bit, and a bad `DCHUBP_CNTL` shift could poll or clear the wrong blanking, timeout, or underflow status.

## Dependencies

- This file is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`, which supplies MMIO register addresses and base indices. This chunk only supplies field positions inside those registers.
- DCN31 resource construction in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header and populates `struct dcn_hubp2_shift` and `struct dcn_hubp2_mask` style tables via `HUBP_MASK_SH_LIST_DCN31`.
- The field-list macros are defined under `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/`, especially `dcn10_hubp.h`, `dcn20_hubp.h`, `dcn30_hubp.h`, and `dcn31_hubp.h`. They use token concatenation through `HUBP_SF(reg_name, field_name, post_fix)`.
- Runtime HUBP implementations in `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/` consume the generated tables through register helper macros from `reg_helper.h`.
- IRQ and DMUB users include this same header for DCN31-family interrupt and firmware-assisted register programming.
- Semantic values come from broader display-core structures and calculations: plane surface format/tiling/address metadata, DCC/TMZ state, cursor attributes, timing generator selection, VM aperture setup, watermarks, QoS timing, flip policy, and interrupt handling.

## Risks And Invariants

- The requested range is not standalone at both ends. It starts after earlier `DC_PERFMON6` groups and ends inside `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS`, before the `REQ_PDE_MEM_PWR_STATE` shift and all status masks.
- Shift/mask pairs must remain aligned: every mask must match the bit offset and width implied by its corresponding shift. The compiler only sees integer constants and will not detect a semantically wrong bit layout.
- Instance families must remain layout-compatible where shared DCN31 code uses instance-0 masks/shifts for all HUBP instances. Divergence between `HUBP0`, `HUBP1`, and `HUBP2` field positions would break that assumption unless resource construction changes.
- Token names are a compile-time contract between generated ASIC headers and shared display code. Renaming a macro can break `HUBP_SF()` concatenation even if the numeric value is unchanged.
- Several fields are status or write-one-to-clear controls: HUBP timeout/underflow clear, surface flip clear, DMDATA fault/underflow clear, HUBPRET line/vblank interrupt clear, and perfmon interrupt ack fields. Wrong masks can clear unrelated hardware state.
- Address programming is split across low/high, primary/secondary, luma/chroma `_C`, and meta-surface registers. Mixing related macro families can silently produce invalid surface, cursor, or metadata addresses.
- Numeric masks use `L`-suffixed 32-bit literals, including high-bit masks such as `0x80000000L`, `0xE0000000L`, `0xF0000000L`, and `0xFF000000L`. Mechanical conversions must preserve the intended unsigned bit patterns.
- Some visible fields are generated but may be unused by the main DCN31 HUBP table. They may still be used by IRQ, DMUB, diagnostic, or future code, so unused-looking macros are not necessarily dead interface.

## Unresolved Cross-Chunk References

- The preceding chunk contains the earlier `DC_PERFMON6` counter groups that lead into this chunk's `DC_PERFMON6_PERFMON_CNTL2` and value/read groups.
- The following chunk contains the rest of `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS`, including `REQ_PDE_MEM_PWR_STATE__SHIFT` and the status masks, plus later `HUBPREQ2`/`HUBPRET2`/cursor/perfmon or subsequent pipe blocks.
- Register addresses and base-index macros are outside this file in `dcn_3_1_2_offset.h`.
- The exact subset of these generated fields used for normal HUBP construction is controlled by `HUBP_MASK_SH_LIST_DCN31` and ancestor list macros, not by this generated header.
- Allowed enum values, reset values, write timing, and hardware side effects are not documented here. They must be inferred from DCN31 programming code, the register generator source, or ASIC documentation.
