# Chunk Research: chunk_007e6b83cb8a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 12295-14794

## Scope

This chunk is a generated AMD DCN 3.0 mask/shift header slice. It contains preprocessor constants for register bit fields, not executable C. The visible API is a set of `#define` macros whose names encode hardware block, register, field, and whether the value is a bit `__SHIFT` or `_MASK`.

The range starts in the middle of the `HUBPREQ3` register-field block, at `HUBPREQ3_DST_AFTER_SCALER`, after earlier `HUBPREQ3` VM/TLB and blanking fields. It ends inside the `dce_dc_dpp0_dispdec_cnvc_cfg_dispdec` block at `CNVC_CFG0_FCNV_FP_SCALE_R`; the rest of the CNVC scale, color-keyer, and later DPP0 fields continue after this chunk.

## APIs And Data Defined

- Defines 2,114 macros total: 1,057 `__SHIFT` macros and 1,057 matching `_MASK` macros.
- Covers 350 visible register comment sections. These comments are part of the generated organization and identify the register whose field macros follow.
- Continues `HUBPREQ3` with destination timing, prefetch, vblank/flip/nominal timing parameters, per-line delivery, cursor delivery settings, frequency conversion, DRQ limits, and request-side memory power control/status fields.
- Defines `HUBPRET3`, `HUBPRET4`, and `HUBPRET5` field macros for hubp return/DET control, memory power, read-line windows, vblank/read-line interrupts, read-line value/status, and spare/status fields.
- Defines `CURSOR0_3`, `CURSOR0_4`, and `CURSOR0_5` field macros for cursor enable/control, mode, 2x magnification, pitch, line-per-chunk, address, size, position, hot spot, stereo controls, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data fields.
- Defines `DC_PERFMON9`, `DC_PERFMON10`, and `DC_PERFMON11` performance monitor field macros for counter control, counter high/low limits, counter state, perfmon control, run enable start/stop selectors, count-off interrupt state, current-value interrupt/ack bits, and high/low counter reads.
- Defines complete repeated `HUBP4` and `HUBP5` hub pipe field blocks for surface pixel format, rotation, mirroring, alpha plane enable, address config, tiling config, primary/secondary viewport start and dimension fields, request-size config, hubp control, clock control, VMPG config, and DCFCLK/DPPCLK measurement windows.
- Defines complete repeated `HUBPREQ4` and `HUBPREQ5` blocks for surface pitch, VMID, primary/secondary luma/chroma surface addresses, metadata surface addresses, surface control/TMZ/DCC fields, flip control, flip interrupts, in-use and earliest-in-use addresses, expansion modes, TTU/QoS controls, DMDATA VM control, VM aperture, L1 TLB control, blank offsets, destination and prefetch timing, vblank/flip/nominal request timing, cursor request settings, and request memory power state.
- Starts `DPP_TOP0` field definitions for DPP clock gating, soft reset, CRC value/control, and host read rate control.
- Starts `CNVC_CFG0` field definitions for surface pixel format, alpha plane enable, format expansion/conversion/bypass/clamp/update/crossbar control, and fixed-point conversion bias/scale fields.

## Control Flow

There is no local control flow. The chunk contributes constants that are expanded by the preprocessor wherever DCN 3.0 display code reads, writes, masks, shifts, or updates hardware registers.

The implicit runtime flow is hardware programming in other driver files:

- Higher-level DC code selects the DCN 3.0 register map for the active ASIC.
- Register access helpers use companion offset macros to address a register and use these field macros to pack or extract field values.
- Surface programming paths configure HUBP/HUBPREQ surface format, tiling, addresses, VMID, DCC/TMZ, viewport, prefetch, TTU/QoS, and flip state.
- Cursor and DMDATA paths configure cursor fetch addresses, position/size/hot spot, stereo behavior, memory power, QoS, and metadata transfer state.
- Power-management and diagnostic paths use memory-power, clock-control, read-line, interrupt, and perfmon fields to observe or control display hardware state.

## State And Data Effects

- This chunk declares no storage and mutates no C state.
- The constants indirectly affect MMIO hardware state through consumers. Incorrect masks or shifts would cause writes to land in the wrong field bits or reads to decode the wrong status bits.
- Many fields are status/control pairs or write-one-clear style fields by convention, such as flip interrupt status/clear, timeout/underflow clear, DMDATA fault/underflow clear, perfcounter interrupt status/ack, and memory power force/disable/status. Callers must preserve the intended bit semantics from the hardware spec.
- Repeated instance suffixes are significant. `HUBPREQ4_*` and `HUBPREQ5_*`, or `DC_PERFMON10_*` and `DC_PERFMON11_*`, have parallel field layouts but target different hardware instances.
- Several masks span high bits of a 32-bit register, for example interrupt ack/status fields and full address low fields. Consumers must use unsigned-width-safe operations when composing values.

## Dependencies

- Depends on companion DCN 3.0 offset headers that define the corresponding register addresses, commonly with names matching the register comment prefix.
- Depends on AMDGPU DC register access macros and generated register lists that combine register offsets with these field masks/shifts.
- Depends on the hardware register database that generated this file. The file has no in-source validation for field width, legal values, or access type.
- Depends on repeated generated naming conventions: `<BLOCK><INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `<BLOCK><INSTANCE>_<REGISTER>__<FIELD>_MASK`.
- The visible hardware domains include DC hub pipe fetch/request/return blocks, cursor/DMDATA blocks, DC perfmon blocks, DPP top control, and CNVC format conversion.

## Risks And Invariants

- Manual edits are high risk because this is hardware ABI data. A typo can compile cleanly while corrupting display programming at runtime.
- Every visible field should retain a matched shift and mask. Missing either side breaks common `REG_SET`, `REG_GET`, or generated accessor patterns.
- Repeated instance blocks must remain synchronized unless the hardware database intentionally diverges them. This chunk shows close structural repetition for instances 3, 4, and 5.
- Field names containing status, clear, ack, force, disable, pending, and interrupt are behaviorally sensitive. Misusing their masks can leave hardware events uncleared, clear events unexpectedly, disable memory/clock domains, or misreport pending flips.
- Address fields split into low/high halves and luma/chroma variants must not be mixed. Incorrect pairing can fetch from wrong memory, trigger VM faults, or display corrupt surfaces.
- The chunk boundaries split logical generated blocks, so isolated analysis cannot prove completeness of `HUBPREQ3` or `CNVC_CFG0`.

## Unresolved Cross-Chunk References

- Lines before 12295 contain the earlier portion of `HUBPREQ3`, including VM/TLB and blank offset definitions that lead into the timing fields visible here.
- Lines after 14794 contain the rest of `CNVC_CFG0`, including additional scale fields and color-keyer fields shown immediately after the boundary.
- Companion offset macros for the registers named here are outside this file or elsewhere in the same generated register include tree.
- The driver call sites that use these masks/shifts are outside this chunk, so exact programming sequences for surface flips, VM/DMDATA handling, cursor fetch, read-line interrupts, memory power, and perfmon setup remain cross-file references.
- Legal enumerations for fields such as pixel format, rotation angle, tiling mode, expansion mode, interrupt type, crossbar selection, and QoS mode are not defined in this chunk and must be resolved from hardware documentation or higher-level DC enum mappings.
