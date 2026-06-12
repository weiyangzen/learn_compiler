# Chunk Research: chunk_2027e20d90d3_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 13260-15478

## Scope

This chunk is a generated AMD DCN 3.5.0 register shift/mask header segment. It contains C preprocessor constants that encode bit positions and bit masks for hardware register fields. There are no functions, structs, storage definitions, includes, branches, or conditional compilation blocks in the requested range.

The range starts in the middle of the `HUBP1_DCSURF_TILING_CONFIG` register definition: only the last three masks for that register are visible here, while its `SW_MODE` shift/mask and all shift fields are in the previous chunk. From there the chunk covers complete repeated register-field families for HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon instances 1, 2, and most of 3. It ends in the middle of `CURSOR0_3_DMDATA_CNTL`: the `DMDATA_UPDATED` and `DMDATA_REPEAT` masks are visible, but the remaining `DMDATA_MODE` and `DMDATA_SIZE` masks continue after line 15478.

## APIs And Data Contract

The public API is a flat namespace of generated preprocessor symbols. For each visible register field, this header usually provides:

- `<REGISTER>__<FIELD>__SHIFT`: the field's low bit within the 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: the mask used to isolate or update that field.

The constants are intended to be paired with matching register offset/address definitions from DCN 3.5.0 offset headers and AMD display register helper macros. Full-width address and data payload fields use shift `0x0` and mask `0xFFFFFFFFL`; high-address fields commonly use `0x0000FFFFL`; coordinate, pitch, width, and height fields commonly use 14-bit low/high-half masks such as `0x00003FFFL` and `0x3FFF0000L`; control/status fields use narrower masks such as `0x00000001L`, `0x0000000FL`, or high-bit masks like `0x80000000L`.

Major visible API families are:

- `HUBP1`, `HUBP2`, and `HUBP3` display hub pipe fields: surface config, address config, tiling config, primary/secondary viewport start and dimension fields for luma and chroma planes, request-size config, HUBP control, clock control, VMPG config, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3` request-side fields: surface pitch, VMID, primary/secondary surface addresses, chroma surface addresses, primary/secondary meta-surface addresses, surface control, flip control, flip-control extension, flip interrupts, in-use and earliest-in-use address readbacks, expansion mode, TTU/QoS controls, VM aperture controls, TLB controls, blank offsets, destination dimensions, prefetch settings, vblank/flip/nominal timing parameters, per-line delivery timing, cursor settings, reference-to-pixel frequency ratio, DRQ limit, request memory power controls/status, and additional vblank/flip VM/PTE/meta timing parameters.
- `HUBPRET1`, `HUBPRET2`, and `HUBPRET3` return-side fields: return-path control/crossbar fields, memory power controls/status, read-line interval and reported-line controls, read-line windows, vblank/read-line interrupts, read-line values, and read-line status bits.
- `CURSOR0_1`, `CURSOR0_2`, and partial `CURSOR0_3` cursor fields: cursor control, surface address, size, position, hot spot, stereo offsets, destination offset, cursor memory power, DMDATA address, DMDATA control, QoS, status, software control, and software data. The `CURSOR0_3` block is truncated at `DMDATA_CNTL`.
- `DC_PERFMON7` and `DC_PERFMON8` performance-monitor fields: perf counter control, secondary control, counter state, perfmon control, current-value interrupt status/ack, current low value, high value/read select, and low value.

The instance suffixes encode hardware pipe or block instance numbers. For example, `HUBPREQ2_*` macros must be used with the `HUBPREQ2` register addresses, not with the equivalent `HUBPREQ1` or `HUBPREQ3` address macros, even though many bit layouts are identical.

## Control Flow

There is no executable control flow in this chunk. The only local ordering is the generated register-map order:

1. Finish `HUBP1_DCSURF_TILING_CONFIG` and then define the remaining `HUBP1` viewport, request-size, control, clock, VMPG, and measurement-window fields.
2. Define the full `HUBPREQ1` request path, then `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON7`.
3. Repeat the same broad HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon pattern for instance 2, using `DC_PERFMON8`.
4. Repeat the HUBP/HUBPREQ/HUBPRET pattern for instance 3 and enter `CURSOR0_3`, ending before that cursor metadata block is complete.

Runtime control flow is in consumer driver code outside this header. Typical consumers choose an ASIC-specific register address, combine it with these masks and shifts, and perform masked MMIO reads, read-modify-writes, or packed field writes. Several field names imply runtime sequencing that is not represented here: surface address programming, update locking, flip pending/clear/interrupt handling, vblank timing programming, TTU/QoS setup, memory-power force/status polling, clock gating, soft reset, cursor image updates, DMDATA update/repeat/status handling, and perfmon run/interrupt/ack sequencing.

## State And Semantics

This chunk defines immutable compile-time metadata. It does not allocate software state and does not access hardware by itself. The fields describe mutable hardware state in the DCN display pipe:

- Surface and viewport state: pixel format, rotation, mirroring, alpha-plane enable, address tiling geometry, pitch/meta-pitch, primary and secondary plane base addresses, chroma plane addresses, metadata addresses, luma/chroma viewport start and dimensions, and destination dimensions after scaling.
- Request and flip state: VMID selection, surface TMZ and DCC enable/status fields, surface update lock, flip type, pending status, stereo-sync flip selection, triple-buffer/GSL controls, in-use and earliest-in-use address reporting, and flip/vblank VM/PTE/meta timing controls.
- Memory request timing and QoS state: swath height, chunk sizes, PTE/meta/VM group sizes, expansion modes, TTU watermarks, fixed QoS levels, ramp disable flags, reference-cycle delivery timing, prefetch/vblank/nominal parameters, per-line delivery timing, and DRQ limit.
- HUBP/HUBPREQ/HUBPRET operational state: blanking, outstanding request indicators, soft reset, VTG selection, timeout/underflow status and clears, clock-gating state, memory power force/disable/low-speed modes, request memory status, return-path DET base/crossbar selection, read-line windows, and vblank/read-line interrupt status.
- Cursor and DMDATA state: cursor enable/request mode, magnification, mode, TMZ, pitch, lines per chunk, latency-measure fields, cursor surface address, dimensions, screen position, hot spot, stereo offsets, destination offset, cursor memory power, DMDATA address/TMZ, DMDATA update/repeat/mode/size, QoS, underflow status, and software DMDATA payload controls. The instance 3 DMDATA control masks are only partially visible.
- Perfmon state: event selection, current-value source, increment and run-enable modes, hardware control selection, restart and interrupt enable, counter-active state, counter state readback, current-value interrupt status/ack bits for counters 0-7, monitor enable/window controls, read selectors, and high/low value readback fields.

The header does not encode legal enum values, reset values, access permissions, write-one-to-clear behavior, or required wait/poll ordering. Names such as `*_MODE`, `*_SEL`, `*_STATE`, `*_STATUS_CLEAR`, `*_UNDERFLOW_CLEAR`, `*_MEM_PWR_FORCE`, and `*_INT_ACK` identify bit layout only; semantic rules must be resolved in consumer code or hardware documentation.

## Dependencies And Consumers

This chunk depends on the wider generated AMD DCN register-header ecosystem:

- Companion DCN 3.5.0 offset/address headers provide register addresses for names such as `HUBP1_DCSURF_PRI_VIEWPORT_START`, `HUBPREQ1_DCSURF_SURFACE_PITCH`, `HUBPRET3_HUBPRET_INTERRUPT`, `CURSOR0_3_DMDATA_CNTL`, and `DC_PERFMON7_PERFCOUNTER_CNTL`.
- AMD display register helper macros/functions combine address definitions with these `__SHIFT` and `_MASK` constants for register field access.
- Higher-level DCN hubp, hubbub/request, cursor, interrupt, and perfmon code is expected to consume these generated symbols through ASIC-specific register tables.
- Adjacent instance blocks in this same file provide the repeated layout context. This chunk visibly relies on instance symmetry across `1`, `2`, and `3`, but the source of truth remains the generated macro name and bit value, not inferred symmetry.

No include guard, generator comment, license text, or alias table is visible inside the requested lines. Those are outside this chunk.

## Risks And Edge Cases

- The chunk boundaries split two register groups. `HUBP1_DCSURF_TILING_CONFIG` begins before line 13260, and `CURSOR0_3_DMDATA_CNTL` continues after line 15478.
- These constants are hardware ABI. An incorrect mask or shift can compile cleanly while programming the wrong bits, corrupting surface geometry, address state, flip behavior, cursor state, interrupt handling, or memory-power controls.
- Repetition across instances 1, 2, and 3 creates copy/paste risk. Many fields have identical masks, so using a `HUBPREQ2` mask with a `HUBPREQ3` address, or a cursor instance 1 mask with a cursor instance 2 address, may look plausible but targets the wrong hardware block.
- Several control/status groups include clear, ack, status, pending, and interrupt-enable fields. Generic read-modify-write code must respect side effects such as write-one-to-clear or write-one-to-ack; this header does not distinguish read-only, write-only, sticky, or self-clearing bits.
- High-bit masks use `L`-suffixed constants such as `0x80000000L`, `0xF0000000L`, and `0xFFFC0000L`. Consumers should use the established unsigned register helper path rather than ad hoc signed arithmetic.
- Address fields are split into low 32-bit and high 16-bit pieces, with VMID sometimes sharing a high-address register. Code must keep low/high/VMID writes aligned and correctly ordered.
- Chroma (`_C`) and luma/non-`_C` fields often have parallel layouts but control different planes. Accidentally reusing the wrong suffix can misprogram chroma pitch, viewport, surface address, or timing without a compiler diagnostic.
- Timing and QoS fields such as TTU, vblank, flip, prefetch, nominal, and per-line delivery parameters are just bit layouts. Valid value ranges and inter-field relationships are not enforced by the macros.

## Unresolved Cross-Chunk References

- The beginning of `HUBP1_DCSURF_TILING_CONFIG`, including its register comment and all visible shift definitions plus `SW_MODE_MASK`, is in the previous chunk.
- The `HUBP1_DCSURF_SURFACE_CONFIG` and `HUBP1_DCSURF_ADDR_CONFIG` groups are before this range; only later `HUBP1` fields are visible here.
- The remainder of `CURSOR0_3_DMDATA_CNTL`, specifically `DMDATA_MODE_MASK` and `DMDATA_SIZE_MASK`, and the following `CURSOR0_3_DMDATA_QOS_CNTL`, `DMDATA_STATUS`, `DMDATA_SW_CNTL`, and `DMDATA_SW_DATA` fields continue after line 15478.
- Matching DCN 3.5.0 register offset/address macros are outside this shift/mask chunk.
- Legal enum values, reset values, access permissions, register side effects, interrupt clear/ack semantics, and required programming sequences must be resolved from consumer driver code, adjacent generated headers, or hardware documentation.
