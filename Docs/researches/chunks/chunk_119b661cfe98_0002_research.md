# Chunk Research: chunk_119b661cfe98_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 2740-5276

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 register-offset header. It contains C preprocessor register constants using the `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` naming convention. The visible range starts at `regDCHUBBUB_DCC_STAT2_BASE_IDX`, which is the base-index partner for a register offset defined before this chunk, then continues through DCHUBBUB, VM request, HUBP0-HUBP3, DPP0-DPP1, and the beginning of DPP2 CNVC config registers.

The content is data-only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range. The chunk has 1,194 complete register-offset macros and 1,195 visible `_BASE_IDX` macros; the one-count surplus comes from the chunk starting with a cross-boundary `_BASE_IDX` macro.

## APIs And Data Defined

The public API surface is a large set of macro constants consumed by AMD display register-table code:

- `reg<REGISTER>` macros define register offsets, for example `regDCHUBBUB_ARB_DF_REQ_OUTSTAND 0x04f9`, `regDCN_VM_CONTEXT0_CNTL 0x0559`, `regHUBP0_DCSURF_SURFACE_CONFIG 0x05e5`, `regCM0_CM_CONTROL 0x0d20`, and `regDPP_TOP2_DPP_CONTROL 0x0f9b`.
- `reg<REGISTER>_BASE_IDX` macros define the base segment index paired with each offset. In this chunk the visible value is consistently `2`.
- Address-block comments preserve the generated hardware block grouping and per-instance base address, such as HUBP1 at base `0x370`, HUBP2 at `0x6e0`, HUBP3 at `0xa50`, DPP1 at `0x5ac`, and DPP2 at `0xb58`.

Major visible macro groups include:

- End of DCHUBBUB return-path definitions: compression buffer, DET controls, memory power controls/status, and debug control.
- DCHUBBUB hubbub core registers: arbitration limits, QoS force, DRAM state control, user retraining, watermark sets A-D, self-refresh/Z8 entry and exit watermarks, UCLK/FCLK p-state watermarks, fractional urgent bandwidth, host VM, MALL, timeout, global timer, surface-check address registers, VTG0-VTG3 control, soft reset, clocks, performance measurement, vline snapshot, timeout interrupt status, FMON, and test debug index/data.
- DCHUBBUB perf monitor `DC_PERFMON6`.
- VM request interface: `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15` controls, page-table base addresses, start/end addresses, protection fault defaults, bank controls, retry fault controls, fault status/address/client registers, and VM invalidation engine registers.
- HUBP0-HUBP3 repeated instance blocks: `HUBP*_DCSURF_*`, blank/status/clock/reset/MALL controls, `HUBPREQ*_DCSURF_*` request and tiling metadata, VMID and flip controls, cursor request fields, DCC metadata controls, DMDATA controls, urgency/watermark levels, no-outstanding controls, flip status, power-gating counters, and request status registers.
- HUBPRET0-HUBPRET3 return-path blocks: control, CRC, memory power, read line config/control/status, and debug controls.
- Cursor blocks `CURSOR0_0` through `CURSOR0_3`: cursor control, position, hotspot, color registers, surface addresses, size, settings, update, secondary surface, DCC control, and DMDATA.
- HUBP perf monitors `DC_PERFMON7` through `DC_PERFMON10`.
- DPP0-DPP1 top, CNVC config, CNVC cursor, DSCL, CM, and DPP perf monitor blocks.
- Start of DPP2 top and CNVC config definitions, ending after `regCNVC_CFG2_FCNV_FP_SCALE_G_BASE_IDX`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence executable paths indirectly through compile-time register-list construction:

1. DCN 3.5 display code includes this offset header together with the matching mask/shift header.
2. Register-table macros paste symbolic register names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Register access helpers combine the offset with the selected base segment to form an MMIO address.
4. Driver code reads, writes, or updates the resulting hardware registers during display initialization, plane programming, VM setup, cursor updates, scaling/color programming, watermark programming, power management, performance monitoring, and debug paths.

A wrong macro value does not change C branch structure directly, but it changes which hardware register later read/write code reaches, which can alter display behavior, hangs, power transitions, VM fault handling, cursor state, or color/scaler programming.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data used to address mutable display hardware state.

Consumer-visible state affected by these offsets includes:

- DCHUBBUB arbitration and watermark state, including self-refresh, Z8, UCLK/FCLK p-state, urgent bandwidth, host VM, MALL, timeout, and clock/reset controls.
- VM context and fault state for contexts 0-15, invalidation engines, page-table bases, address ranges, protection defaults, retry fault behavior, and fault reporting.
- HUBP plane state for four instances, including surface layout, tiling, DCC metadata, viewport/flip/cursor request metadata, VMID selection, blanking, MALL/cache status, urgent levels, and request diagnostics.
- HUBPRET return-path state, including CRC capture, memory power, and read-line status.
- Cursor state for four pipe instances, including position, hotspot, color, surface addresses, size, DCC, and DMDATA.
- DPP top, converter, cursor, scaler, and color-management state for DPP0 and DPP1, plus the beginning of DPP2 converter state.
- DC performance-monitor counter/control state for DCHUBBUB, HUBP0-HUBP3, and DPP0-DPP1.

Because every visible `_BASE_IDX` is `2`, this chunk assumes these DCN 3.5 display registers are addressed through the same generated base-segment index. The numeric offsets still vary by block and instance and must remain paired with their exact register names.

## Dependencies

- The matching bitfield definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`; this offset chunk alone cannot describe field widths, masks, shifts, or legal values.
- Absolute MMIO addresses depend on generated base-address data and register access macros outside this file, commonly through `BASE(...)`, `DCE_BASE`, or equivalent display register helper infrastructure.
- Consumers are AMDGPU display/DCN source files that build DCN 3.5 register tables for DCHUBBUB, HUBP, DPP, DSCL, CM, cursor, perfmon, and VM handling.
- The chunk depends on the generated naming contract shared with the rest of the DCN headers: token-pasting users require exact `reg` prefixes, instance numbers, suffixes, and `_BASE_IDX` partner names.
- Adjacent chunks of the same file provide the opening include guard, earlier offset partners, later DPP2/DPP3 and remaining display blocks, and the closing `#endif`.

## Risks And Invariants

- Register-map fidelity is the main invariant. Any manual change to a numeric offset or base index can silently redirect MMIO to the wrong hardware register while still compiling.
- Offset and `_BASE_IDX` macros must stay paired by exact name. This chunk starts with `regDCHUBBUB_DCC_STAT2_BASE_IDX` whose offset macro is in the previous chunk, so local pair-count checks must account for that boundary.
- Repeated instance blocks have similar names but different offsets. HUBP0-HUBP3, HUBPREQ0-HUBPREQ3, HUBPRET0-HUBPRET3, cursor instances, DPP0-DPP2, CM0-CM1, DSCL0-DSCL1, and perfmon instances must not be collapsed or copied across instance numbers.
- Address-block base comments are documentation for the generated map and help explain the instance strides. They should remain aligned with the following macro group even though the C preprocessor ignores them.
- Many register families have sequential-looking offsets, but gaps are normal in generated hardware maps. Gap filling or duplicate/gap "cleanup" would be unsafe without the upstream register database.
- The DPP color-management blocks are large and regular, especially gamma correction RAM A/B registers and region pairs. Off-by-one errors in these names can compile but program the wrong color channel or RAM bank.
- The chunk ends mid-address-block inside DPP2 CNVC config, so any standalone analysis will report DPP2 CNVC as incomplete by construction.

## Unresolved Cross-Chunk References

- The offset macro paired with the first visible line, `regDCHUBBUB_DCC_STAT2`, is defined before line 2740.
- The DCHUBBUB return-path address-block header and earlier return-path CRC/DCC/stat registers are before this range.
- The rest of DPP2 CNVC config after `regCNVC_CFG2_FCNV_FP_SCALE_G_BASE_IDX` continues after line 5276, including at least the remaining scale/color-key/pre-CSC style registers visible in the next lines.
- Later chunks are needed for the remaining DPP2 blocks, later DPP/HUBP instances if present, other display blocks, and the file's closing guard.
- Field-level meaning, reset values, access permissions, and legal programming sequences require the matching `dcn_3_5_0_sh_mask.h`, generated register database, and consuming DCN 3.5 driver code.
- Absolute register addresses cannot be reconstructed from this chunk alone because the base segment table and register access macros are outside the requested range.
