# Chunk Research: chunk_ab74892cd841_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 7222-9890

## Scope

This chunk is a generated-style slice of the DCN 3.1.2 shift/mask register header. It defines preprocessor constants for bit shifts and bit masks in display MMIO registers. There are no functions, structs, enums, global variables, include directives, or executable statements in this range.

The range contains 2,063 `#define` lines. The exported API surface is entirely macro-based:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position for a hardware field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for that field.

The chunk starts inside the `VGA_STATUS` field definitions, continues through MCIF writeback, MMHUBBUB, Azalia audio, DCHUBBUB, SDPIF, return path, VM request interface, and ends inside the `DC_PERFMON6` performance monitor block.

## APIs And Data Defined

Major register families covered in this chunk:

- VGA and legacy display selection fields: `VGA_STATUS`, `VGA_INTERRUPT_CONTROL`, `VGA_STATUS_CLEAR`, `VGA_INTERRUPT_STATUS`, `VGA_MAIN_CONTROL`, `VGA_TEST_CONTROL`, `VGA_QOS_CTRL`, `D3VGA_CONTROL` through `D6VGA_CONTROL`, and `VGA_SOURCE_SELECT`. These expose status, interrupt mask/clear/status bits, VGA readback source selection, timeout/test controls, QoS fields, and per-pipe VGA mode/timing/rotation controls.
- `dce_dc_mmhubbub_vgaif_dispdec`: `MCIF_CONTROL`, write-combine timeout, and phase outstanding counters. These fields describe memory-controller latency-counter controls and outstanding request counters.
- `dce_dc_mmhubbub_mcif_wb0_dispdec`: MCIF writeback buffer-manager fields for enable, software interrupt enable/ack, slice/overrun interrupt enable, software lock, address-fence enable, current/next buffer status, active/locked/overflow/disable/mode fields for buffers 1-4, Y/C buffer addresses, high address bits, pitches, luma/chroma sizes, resolutions, VCE handoff controls, P-state and SCLK-change behavior, clock gating, self-refresh, VMID control, and minimum time-to-open fields.
- `dce_dc_mmhubbub_mmhubbub_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON4` control, count-value selection, counter state, perfmon state, counter-off interrupt configuration/status/ack, and counted-value low/high fields.
- `dce_dc_mmhubbub_mmhubbub_dispdec`: MMHUBBUB watermarks, warmup address/control/status, writeback watermark controls, outstanding counters, VGA source split, memory power status/control, clock control, soft reset, DMU interface error status, client unit ID, and warmup VMID control.
- Azalia HDA controller/root/misc fields: controller clock gating, audio DTO programming, SOCCLK control, underflow filler samples, DMA controls, RIRB/DP/CORB controls, cyclic buffer sync/position, payload capability, stream arbitration, CRC controls/results, memory power controls/status, codec root vendor/revision/channel/resync/function capability fields, power/reset/subsystem/converter synchronization controls, audio port connectivity, GTC group offsets, and `AZ_CLOCK_CNTL`.
- `dce_dc_hda_az_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON5` mirrors the same perf-counter/perfmon field schema used by `DC_PERFMON4`, but associated with the HDA/Azalia block.
- Azalia stream and endpoint windows: `AZF0STREAM0` through `AZF0STREAM15` index/data fields, `AZF0ENDPOINT0` through `AZF0ENDPOINT7` index/data fields, and `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` index/data fields. These define indexed access windows, not the endpoint payload layout itself.
- `dce_dc_dchubbubl_hubbub_dispdec`: DCHUBBUB arbitration, QoS, DRAM/P-state/self-refresh/Z8 watermark sets A-D, fractional urgent bandwidth fields, HostVM control, watermark-change controls, timeout enable, global timer, surface-check addresses, VTG controls, soft reset, clock controls, DCFCLK control, performance-measurement controls, vline snapshot, timeout detection/interrupt status, FMON control, and debug index/data fields.
- `dce_dc_dchubbubl_hubbub_sdpif_dispdec`: SDPIF configuration fields, VM physical request fields, forced IO status fields, framebuffer/AGP/HBM address-window fields, local HBM lock control, and SDPIF memory power control/status.
- `dce_dc_dchubbubl_hubbub_ret_path_dispdec`: return-path DCC configuration fields for pipes 0-7, memory power control/status, CRC controls and CRC value readbacks, DCC statistic controls/results, compbuf controls, DET controls, memory power mode controls/status, and compbuf reserved-space accounting.
- `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`: `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15` page-table control, base, start, and end logical page fields, plus default address, VM fault control/status, and VM fault address fields.
- `dce_dc_dchubbubl_dchubbub_dcperfmon_dc_perfmon_dispdec`: beginning of the `DC_PERFMON6` perf-counter/perfmon field schema. This chunk includes `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, and `PERFMON_CNTL`; the next `PERFMON_CNTL2` register starts after the requested range.

## Control Flow

There is no runtime control flow in this header slice. The preprocessor content is also unconditional within the requested range: no `#if`, `#ifdef`, `#include`, or `#undef` appears here.

The only ordering is the generated register-map ordering. Consumer code supplies runtime behavior by combining these shift/mask macros with matching offset macros from `dcn_3_1_2_offset.h` and register helper macros such as `REG_GET`, `REG_UPDATE`, `SF`, `SR`, `SRI`, and related AMD display register table helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, acquire locks, or mutate driver state.

The macros indirectly affect hardware programming wherever they are used by AMDGPU display code:

- VGA status and interrupt fields gate legacy VGA access detection, status clearing, source selection, test behavior, and QoS programming.
- MCIF writeback fields control display writeback buffer ownership, active buffer selection, address fencing, luma/chroma address programming, interrupt delivery, and power/clock behavior.
- MMHUBBUB and DCHUBBUB fields control display memory arbitration, urgent watermarks, self-refresh and DRAM clock-change permission, HostVM behavior, timeout/error detection, warmup accesses, and memory power states.
- Azalia fields control display audio clocking, DMA, ring-buffer windows, payload capacity, codec-function parameters, indexed stream/endpoint access, CRC checking, and memory power state.
- VM request fields describe per-VMID page table configuration, address ranges, default/fault addresses, fault status, and fault interrupt behavior.
- Perfmon fields expose programmable event selection, counter state, counted-value type, counter-off interrupt handling, and low/high counter value access for the MMHUBBUB/HDA/DCHUBBUB performance monitors.

Incorrect constants here would not fail locally at compile time if names still exist, but would cause consumer register helpers to read, preserve, clear, or set the wrong hardware bits.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies matching register offsets and base indices for the register names whose fields are defined here.
- DCN 3.1 display code includes this header from `display/dmub/src/dmub_dcn31.c`, `display/dc/irq/dcn31/irq_service_dcn31.c`, and `display/dc/resource/dcn31/dcn31_resource.c`.
- DCHUBBUB field names in this range are consumed by hubbub register tables and methods, especially DCN 3.1 code and shared hubbub paths for DRAM-state forcing, self-refresh/P-state policy, and VM fault reporting.
- MCIF writeback fields match MCIF/DWB register tables and methods in display writeback code. The field layout must stay aligned with the per-instance MCIF writeback offsets.
- The `DCN_VM_CONTEXTn_*` pattern depends on consumers selecting the correct VMID/context index and programming the matching high/low base, start, and end address registers consistently.
- The generated macro namespace is global after inclusion. It assumes the build does not include incompatible ASIC shift/mask headers with conflicting register names in the same translation unit.
- Hardware register database generation is an external dependency. This source slice records generated constants; it does not contain enough information to verify them against silicon documentation.

## Risks And Invariants

- Boundary risk: the chunk starts at line 7222, inside `VGA_STATUS`. The `//VGA_STATUS` comment and `VGA_STATUS__VGA_MEM_ACCESS_STATUS__SHIFT` are immediately before the range, so this chunk alone shows three of four shifts but all four masks.
- Boundary risk: the chunk ends at line 9890 with the last `DC_PERFMON6_PERFMON_CNTL` mask. `DC_PERFMON6_PERFMON_CNTL2` and subsequent `DC_PERFMON6` counter-value/interrupt fields begin after the requested range.
- Shift/mask pairs must remain synchronized. A field's `__SHIFT` and `_MASK` are both required by AMD display register helper macros; changing only one side creates silent bitfield corruption.
- Repeated instance families are easy to damage mechanically: VGA pipe controls `D3`-`D6`, MCIF buffers 1-4, Azalia streams 0-15, endpoints 0-7, input endpoints 0-7, DCHUBBUB watermark sets A-D, return-path DCC configs 0-7, and VM contexts 0-15 differ mostly by numeric suffix.
- Several fields are write-one-to-clear or acknowledge-like by name, including VGA status clear, MCIF software interrupt ack, perfmon interrupt ack, timeout interrupt ack, and VM fault clear. Consumer code must preserve the intended write semantics; this header only exposes bit positions.
- Address fields are split into high/low or MSB/LSB registers. VM page-table bases, logical-page ranges, fault/default addresses, buffer addresses, surface-check addresses, HBM/AGP/framebuffer windows, and DCC/CRC data depend on consumers combining halves in the correct order and width.
- Power-management and clocking fields are global or shared at block scope. Mistakes in MMHUBBUB/DCHUBBUB/Azalia memory power, clock gating, self-refresh, DRAM clock-change, or DCFCLK controls can affect multiple display paths.
- Performance-monitor blocks share a common schema across `DC_PERFMON4`, `DC_PERFMON5`, and `DC_PERFMON6`; copy or generation mistakes can make a monitor count the wrong event, use the wrong run-enable source, or report/ack interrupts incorrectly.
- The header provides field layout only, not sequencing rules. Required delays, polling loops, lock ordering, and safe programming points live in consumer code or hardware documentation.

## Unresolved Cross-Chunk References

- The earlier part of the VGA block is outside this range, including `D2VGA_CONTROL`, the `//VGA_STATUS` marker, and `VGA_STATUS__VGA_MEM_ACCESS_STATUS__SHIFT`.
- The matching register offset macros for all fields are in `dcn_3_1_2_offset.h`, not this file.
- Later `DC_PERFMON6` fields after `DC_PERFMON6_PERFMON_CNTL` are outside this chunk, beginning with `DC_PERFMON6_PERFMON_CNTL2`.
- File-level license, include guard, earlier register blocks, later register blocks, and final `#endif` are outside this range.
- Runtime register sequencing for MCIF writeback, hubbub arbitration/watermarks, Azalia audio, VM faults, and perfmon programming is resolved only by the C source files that consume these macros.
