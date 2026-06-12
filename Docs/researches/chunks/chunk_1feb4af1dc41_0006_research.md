# Chunk Research: chunk_1feb4af1dc41_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`  
Line range: 11028-13247

## Scope

This chunk is a generated-style register bitfield header segment. It contains only C preprocessor `#define` constants for register-field shifts and masks; it declares no functions, structs, enums, variables, inline helpers, includes, or executable control flow. The exposed API surface is the macro namespace consumed by AMD DCN 3.5.1 display driver code that packs, masks, shifts, reads, writes, or decodes hardware register fields.

The chunk begins in the middle of the `DC_PERFMON4_PERFCOUNTER_CNTL2` field list and ends in the middle of `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION`, so both boundaries depend on adjacent chunks for complete per-register coverage.

## APIs and Macro Groups

- `DC_PERFMON4_*` lines 11028-11129: finishes the DC performance monitor 4 counter control block. It defines counter control 2 fields, eight counter state/status selectors, perfmon run/control fields, counter-value interrupt status/ack bits, and high/low counter value access masks.
- `AZF0ENDPOINT*`, `AZF0STREAM*`, and `AZF0INPUTENDPOINT*` lines 11130-11487: indexed register/data access macros for Azalia codec endpoints 0-7, streams 8-15, and input endpoints 0-7. Index masks are narrow (`0x00003FFF` or `0x000000FF`), while data masks are full 32-bit.
- `AZALIA_*`, `CC_RCU_*`, and `REG_DC_AUDIO_*` lines 11162-11407: audio controller, DTO, DMA/cache-snoop/isoc controls, CRC engines, memory power state, codec function parameters/control, port-connectivity overrides, and GTC group offsets.
- `DCHUBBUB_*`, `COMPBUF_*`, `SURFACE_CHECK*`, `VTG*`, `DCFCLK_*`, and `FMON_*` lines 11488-12005: DCHUBBUB SDPIF configuration, VM aperture fragments, force-IO status, memory-power controls/status, CRC/debug/stat counters, arbitration/watermarks, hostvm controls, surface-check address slots, VTG enables, soft reset/clock control, latency/performance measurement, timeout detection, and frame-monitor fields.
- `DC_PERFMON5_*` lines 12006-12131: complete performance monitor 5 field set, following the same macro shape as `DC_PERFMON4` and `DC_PERFMON6`: counter control, control2, state selectors, perfmon control, interrupt/status/ack, and counter value high/low registers.
- `DCN_VM_CONTEXT0..15_*` plus VM default/fault fields lines 12132-12421: per-context page-table depth/block-size and page-table base/start/end address fields for 16 VM contexts, followed by default address and VM fault control/status/address decode fields.
- `HUBP0_*` lines 12422-12585: HUBP pipe 0 surface configuration, address/tiling/viewports, request-size config, hubp control, clock control, VMPG config, and DCFCLK/DPPCLK measurement window fields.
- `HUBPREQ0_*` lines 12586-12919: HUBP request pipe 0 surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, surface control, flip control/interrupt/in-use tracking, TTU/QoS, VM/TLB, blanking/prefetch/vblank/flip/nominal timing parameters, cursor delivery, destination timing, and request memory power fields.
- `HUBPRET0_*` lines 12920-13005: HUBP return pipe 0 control, memory power, read-line controls/status/value, and interrupt fields.
- `CURSOR0_0_*` lines 13006-13091: cursor plane 0 controls, address/size/position/hotspot, stereo controls, memory power, DMData address/control/QoS/status/software data fields.
- `DC_PERFMON6_*` lines 13092-13217: complete performance monitor 6 field set, matching the repeated perfmon register pattern.
- `HUBP1_*` lines 13218-13247: begins HUBP pipe 1 surface configuration, address config, tiling config, primary viewport start, and the first two shift definitions for primary viewport dimensions.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time textual substitution:

1. Register-access code references a macro such as `HUBPREQ0_DCSURF_FLIP_CONTROL__SURFACE_FLIP_PENDING_MASK`.
2. The preprocessor substitutes the literal bit mask or shift.
3. Higher-level register helper macros/functions in other files use the value to extract or construct register fields.

The repeated per-register convention is consistent: field `__SHIFT` constants appear before matching field `_MASK` constants for the same register. Several repeated hardware instances use the same field layout with a different instance prefix, for example `DCN_VM_CONTEXT0..15`, `DC_PERFMON4..6`, and the transition from `HUBP0` to `HUBP1`.

## State Model

The chunk does not allocate or mutate software state. It describes hardware state encoded in MMIO registers:

- Perfmon state includes counter active bits, run/stop selectors, interrupt status/ack bits, counted value selection, and high/low counter values.
- Azalia state includes endpoint/stream index/data windows, DTO phase/module, DMA behavior, CRC status/results, codec power/reset/subsystem state, and audio port connectivity overrides.
- DCHUBBUB state includes SDPIF credit/error/status bits, VM aperture address ranges, memory-power force/disable/state bits, CRC/debug/performance counters, arbitration watermarks, DRAM/p-state/c-state force controls, timeout status/interrupt bits, and global timer controls.
- DCN VM state includes page-table context configuration for contexts 0-15 and fault default/status/address reporting.
- HUBP/HUBPREQ/HUBPRET/CURSOR state includes surface format/tiling/viewports, request sizing, surface addresses, flip state/interrupts, in-use addresses and VMIDs, TTU/QoS timing, VM/TLB controls, memory power, read-line events, and cursor DMData controls.

## Dependencies

- These macros depend on the surrounding generated header contract: names encode `REGISTER__FIELD_SHIFT` and `REGISTER__FIELD_MASK` for use by AMDGPU display register helper code.
- Actual register offsets are not present in this chunk; consumers must pair these masks/shifts with address definitions from corresponding DCN 3.5.1 register offset headers or earlier/later sections of the same generated include set.
- Correct use depends on kernel register helper macros that apply masks and shifts consistently. The chunk itself provides no type checking, range checking, side-effect ordering, locking, or MMIO access sequencing.
- Several hardware blocks represented here are part of a larger repeated-instance model. Missing adjacent chunks likely contain the start of `DC_PERFMON4_PERFCOUNTER_CNTL2`, earlier perfmon 4 definitions, later `HUBP1`/`HUBPREQ1` definitions, and other instance repetitions.

## Risks and Edge Cases

- Boundary incompleteness: line 11028 starts after earlier `DC_PERFMON4_PERFCOUNTER_CNTL2` fields, and line 13247 ends before the matching masks for `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION`; a merged report must not treat this chunk as complete for those registers.
- Macro-only API risk: consumers can combine a mask with the wrong shift or register prefix without compiler diagnostics because all values are integer literals.
- Generated-data drift: a single incorrect literal can silently misprogram hardware. High-risk areas include VM page-table/fault fields, DCHUBBUB arbitration/watermark controls, surface address high/low fields, and flip/interrupt status bits.
- Repetition risk: many register instances have near-identical layouts (`DCN_VM_CONTEXT0..15`, perfmon 4/5/6, surface address luma/chroma variants). Mechanical copy or generation errors can be hard to spot by review because differences are mostly numeric suffixes.
- Status/clear/ack fields share registers with ordinary controls in multiple groups. Driver code must preserve unrelated bits when acknowledging interrupts or clearing sticky status.
- Full-width masks such as `0xFFFFFFFFL` are intentionally used for data/address/value registers, but they provide no semantic bounds for physical address width, VM page number width, or hardware-valid enum values.

## Unresolved Cross-Chunk References

- `DC_PERFMON4_PERFCOUNTER_CNTL2` begins before line 11028. Earlier shift fields such as `PERFCOUNTER_COUNTED_VALUE_TYPE` and `PERFCOUNTER_HW_STOP1_SEL` are not visible here, though their masks are visible.
- The broader `DC_PERFMON4` register set likely starts in the previous chunk; only its tail appears here.
- `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION` is cut off at line 13247 after the width/height shift definitions. Its masks and the rest of the `HUBP1` family must be resolved from the next chunk.
- This chunk defines `HUBP0` and `HUBPREQ0`/`HUBPRET0` extensively but only begins `HUBP1`; other pipe instances are outside this chunk.
- Register address definitions and consumer-side helper macros are outside this line range, so this chunk alone cannot prove which fields are actively used or how write ordering is enforced.
