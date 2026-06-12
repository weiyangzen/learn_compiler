# Chunk Research: chunk_90180a85151e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 4865-7531

## Scope

This chunk is a generated register bitfield metadata slice from the DCN 3.1.5 shift/mask header. It contains only C preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for hardware registers. There are no functions, structs, enums, inline helpers, includes, or executable statements in the requested range.

The range starts inside the `DC_PERFMON3_PERFMON_CNTL2` register definition: the first two visible lines are `PERFMON_RUN_ENABLE_START_SEL` and `PERFMON_RUN_ENABLE_STOP_SEL` shifts, while the earlier `PERFMON_CNTOFF_INT_TYPE` and `PERFMON_CLK_ENABLE` shifts are just before the chunk. The range ends inside the `DCN_VM_CONTEXT8_*` register family after `DCN_VM_CONTEXT8_PAGE_TABLE_BASE_ADDR_HI32`; the remaining context-8 page table address macros continue after line 7531.

Major address blocks visible in this chunk:

- `dce_dc_mmhubbub_vga_dispdec`: legacy VGA, VGA register file, palette/DAC, CRTC/SEQ/GRPH indexed ports, display-pipe VGA controls, source selection.
- `dce_dc_mmhubbub_vgaif_dispdec`: MCIF global controls and outstanding counters.
- `dce_dc_mmhubbub_mcif_wb0_dispdec`: writeback MCIF buffer manager, four writeback buffers, buffer addresses/sizes/resolutions, QoS, VMID, P-state/self-refresh controls.
- `dce_dc_mmhubbub_mmhubbub_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON4_*` counter control, state, interrupt, and value fields.
- `dce_dc_mmhubbub_mmhubbub_dispdec`: MMHUBBUB warmup, watermarks, power, clock, reset, source split, client unit, and error status fields.
- `dce_dc_hda_azf0controller_dispdec`, `dce_dc_hda_azf0root_dispdec`, and `dce_dc_hda_az_misc_dispdec`: Azalia/HDA audio controller, codec root, DMA, CRC, stream support, memory power, connectivity, and clock controls.
- `dce_dc_hda_az_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON5_*` performance monitor fields for the audio block.
- `dce_dc_hda_azf0stream0_dispdec` through `stream15`, endpoint0 through endpoint7, and inputendpoint0 through inputendpoint7: repeated index/data register pairs for HDA streams and codec endpoints.
- `dce_dc_dchubbubl_hubbub_dispdec`: DCHUBBUB arbitration, watermarks A-D, host VM, timer, surface checkers, VTG controls, soft reset, clocks, timeout detection, performance measurement, and debug fields.
- `dce_dc_dchubbubl_hubbub_sdpif_dispdec`: SDPIF configuration, VM physical request, forced IO status, frame buffer/AGP/local HBM address windows, pipe security levels, and SDPIF memory power fields.
- `dce_dc_dchubbubl_hubbub_ret_path_dispdec`: return path DCC constants, memory power, CRC, DCC statistics, compression buffer, DET, and memory power mode/status fields.
- `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`: VM context page table control/address fields for contexts 0 through the beginning of context 8.

## APIs And Data Model

The effective API is a set of macro names consumed by AMDGPU display code and register helper macros. Each field is represented by two constants:

- `<REGISTER>__<FIELD>__SHIFT`: the low-bit offset used when packing or extracting a field value.
- `<REGISTER>__<FIELD>_MASK`: the already-shifted mask used to isolate or update the field in a 32-bit register value.

All values are integer literals, mostly 32-bit masks with an `L` suffix. Many whole-register payload fields use `0xFFFFFFFFL`, while narrower fields use masks such as `0x0000000FL`, `0x0000FFFFL`, or high-half masks such as `0xFFFF0000L`.

Important repeated API families:

- `DC_PERFMON3`, `DC_PERFMON4`, and `DC_PERFMON5` expose performance counter event selection, counter state, run/stop gating, interrupt status/ack bits, high/low counter value readback, and read selector fields. `DC_PERFMON3` is only a tail fragment in this chunk; `DC_PERFMON4` and `DC_PERFMON5` are complete monitor blocks.
- `VGA_*`, `D1VGA_CONTROL` through `D6VGA_CONTROL`, `CRTC8_*`, `SEQ8_*`, `GRPH8_*`, `ATTR*`, `DAC_*`, `GEN*`, and `VGA_SOURCE_SELECT` provide legacy VGA control, status, indexed access, display-pipe routing, and palette/DAC register metadata.
- `MCIF_WB_*` provides writeback buffer-manager control/status, per-buffer status pairs for buffers 1-4, Y/C addresses and high address bytes, luma/chroma sizes, per-buffer resolutions, arbitration, clock/P-state/self-refresh behavior, VMID, and time-to-urgent fields.
- `MMHUBBUB_*`, `WBIF0_*`, `DCHUBBUB_*`, `COMPBUF_*`, `DET*_CTRL`, and `SURFACE_CHECK*` expose memory hub arbitration, clock/reset/power control, warmup, watermarks, compression buffer sizing, DET sizing, CRC/statistics, and diagnostic fields.
- `AZALIA_*`, `AZF0STREAM*`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`, `CC_RCU_*`, and `REG_DC_AUDIO_*` expose HDA/Azalia controller, stream, endpoint, codec, CRC, DMA, memory power, connectivity, and timing fields.
- `DCN_VM_*` and `DCN_VM_CONTEXT*` expose VM frame-buffer/AGP/local-HBM address windows plus per-context page table depth, block size, base address, start address, and end address fields.

These macros are not self-contained register addresses. They must be paired with address macros from sibling generated headers, typically the corresponding `dcn_3_1_5_offset.h` or register-list headers, and with driver register access helpers that know how to apply masks and shifts.

## Control Flow

No control flow is implemented in this chunk. The preprocessor exposes constants; runtime behavior occurs in callers that include this header and pass these names to register helper macros.

The implied runtime flow in consumers is:

1. Read or prepare a 32-bit hardware register value using an address macro from another generated header.
2. Isolate fields with the `*_MASK` macros and shift them down with `*_SHIFT`, or pack a field value by shifting it left and applying the corresponding mask.
3. Write updated values back through AMDGPU/DC register access helpers, often as part of display initialization, VGA legacy disable/enable paths, writeback setup, audio programming, hubbub watermark programming, VM setup, diagnostics, or interrupt/status handling.

Some register families imply state-machine interactions even though this chunk only defines bits:

- Perfmon fields include enable, active, count-off, interrupt status, and ack bits; caller ordering matters for starting, stopping, reading, and acknowledging counters.
- VGA status/clear/interrupt fields separate status bits, clear bits, and interrupt masks; callers must use the correct register and write semantics.
- MCIF writeback buffer manager fields include enable, lock, current/next buffer, active/new-content/overflow status, and interrupt ack bits; consumers must coordinate buffer ownership with hardware.
- MMHUBBUB and DCHUBBUB watermark/change-control fields include request, select, and done/interrupt bits; callers likely program watermarks then request a controlled update.
- Power-management fields expose force, disable, state, wake/sleep latency, self-refresh, P-state, and memory power mode controls; caller ordering and polling are external to this chunk.
- VM context fields define page-table depth/block size and base/start/end ranges; actual validation and page table programming are performed elsewhere.

## State And Dependencies

This chunk contributes compile-time preprocessor state only. It does not allocate storage, define mutable state, or change program behavior unless included and referenced by C code.

Dependencies visible from the file context:

- The header guard `_dcn_3_1_5_SH_MASK_HEADER` starts near the top of the file, outside this chunk.
- The macro naming scheme depends on generated AMD ASIC register naming: register, field, and either `__SHIFT` or `_MASK`.
- Correct use depends on matching this shift/mask header to the same ASIC's offset/address definitions. Mixing it with another DCN version can silently target the wrong bit layout.
- Consumer code normally depends on register access helpers that combine register address, field mask, and shift macros.
- Hardware semantics are not encoded here. The comments identify address blocks and register names, but reset values, access type, write-one-to-clear behavior, reserved bits, and sequencing requirements must come from hardware specs or consuming driver code.

## Risks

The main risk is generated-data integrity. A wrong bit offset or mask can compile cleanly but cause hardware misprogramming, including broken display routing, incorrect VGA legacy behavior, writeback buffer corruption, audio DMA/CRC malfunction, incorrect memory hub arbitration, power-management hangs, or invalid VM page table windows.

Chunk boundaries are a concrete review risk:

- Lines 4865-4870 are the tail of `DC_PERFMON3_PERFMON_CNTL2`; a chunk-local parser would see masks for fields whose earliest shift definitions start before the range.
- Lines 7524-7531 begin `DCN_VM_CONTEXT8_CNTL` and `DCN_VM_CONTEXT8_PAGE_TABLE_BASE_ADDR_HI32`, while the rest of context 8 continues after this chunk.

Repeated register families create copy/paste and generation risks. Examples include `MCIF_WB_BUF_1` through `BUF_4`, `AZF0STREAM0` through `STREAM15`, endpoint/inputendpoint 0-7, `DCHUBBUB_ARB_*_A` through `_D`, and VM contexts 0-8. A single index mismatch in a macro name or field name could be hard to detect by compilation alone.

Several fields have side-effect-like names: `*_ACK`, `*_CLEAR`, `*_SOFT_RESET`, `*_FORCE`, `*_DIS`, `*_LOCK`, `*_ENABLE`, and `*_STATUS`. The macros do not describe whether bits are read-only, write-one-to-clear, sticky, destructive, or require polling. Consumers must not infer access semantics from the mask name alone.

Wide masks with signed-looking `L` suffixes, especially `0x80000000L`, `0xE0000000L`, and `0xFFFFFFFFL`, rely on the target C implementation's integer widths. Kernel builds generally provide compatible assumptions, but static analysis or code generators should preserve the literal values exactly and avoid narrowing through signed intermediates.

Security and isolation fields are present, including TMZ, VMID, pipe security-level, DMDATA security-level, AGP/local HBM address windows, and VM context ranges. Incorrect use can affect protected-buffer handling or address translation rather than merely display formatting.

## Unresolved Cross-Chunk References

- The beginning of `DC_PERFMON3_PERFMON_CNTL2` is before line 4865, including `PERFMON_CNTOFF_INT_TYPE__SHIFT` and `PERFMON_CLK_ENABLE__SHIFT`.
- The preceding `DC_PERFMON3_PERFCOUNTER_*` and `DC_PERFMON3_PERFMON_CNTL` definitions are outside this chunk but complete the `DC_PERFMON3` monitor block.
- The rest of `DCN_VM_CONTEXT8_*` begins after line 7531, including lower base address, start address, and end address macros.
- Later VM context definitions, likely contexts 9 and beyond, are outside this chunk and are needed to understand the complete supported VM context set.
- Register address definitions are not in this `*_sh_mask.h` file; they must be correlated with the matching generated offset/header files.
- Runtime register access helpers and call sites are outside this chunk; this report cannot determine which of these fields are actively used by the driver versus generated but unused.
