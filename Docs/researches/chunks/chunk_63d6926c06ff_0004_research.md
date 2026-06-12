# Chunk Research: chunk_63d6926c06ff_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 7312-9959

## Scope

This chunk is part of a generated AMD DCN 1.0 register shift/mask header. It exports preprocessor constants only: each visible register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no C functions, structs, enums, runtime branches, or direct register accesses in this range.

The chunk contains 2,070 `#define` entries covering these visible register families:

- `MCIF_WB1_*` writeback buffer address, VCE buffer-manager, NB p-state, watermark, warmup, self-refresh, QoS, and buffer size fields.
- `WBIF0_*`, `WBIF1_*`, `MCIF_*`, `MMHUBBUB_*`, and `VGA_*` MMHUBBUB/VGAIF control, outstanding-counter, power, clock, and reset fields.
- `DC_PERFMON5_*`, `DC_PERFMON6_*`, `DC_PERFMON7_*`, and the beginning of `DC_PERFMON8_*` display performance monitor counter fields.
- `AZF0STREAM0..15_*`, `AZF0ENDPOINT0..7_*`, `AZF0INPUTENDPOINT0..7_*`, and `AZALIA_*` HDA/Azalia stream, endpoint, controller, codec root, CRC, DMA, payload, DTO, and memory-power fields.
- `DCHUBBUB_*`, including SDPIF aperture/AGP/FB/MARC/MMIO/security controls, return-path DCC and CRC fields, arbiter watermark sets A-D, global timing, surface-check, VTG, clock, reset, and performance-measurement fields.
- `HUBP0_*`, `HUBPREQ0_*`, and `HUBPRET0_*` primary plane hubp, request, return, viewport, tiling, surface-address, flip, VM, TTU/QoS, blanking, prefetch, delivery, memory-power, read-line, and interrupt fields.
- `CURSOR0_*` cursor control, surface address, size, position, hot spot, stereo, destination offset, and cursor memory-power fields.

## API Surface

The API exposed by this chunk is a large macro namespace consumed by AMD display code through register helper patterns such as read/modify/write, bitfield update, and generated register tables. The naming convention is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for the same field.

Most single-field registers expose one shift at `0x0` and a width-specific mask, for example full 32-bit address fields use `0xFFFFFFFFL`, high-address fragments use smaller masks, and offset/size fields use masks such as `0x0003FFFFL` or `0x000FFFFFL`. Multi-field control registers expose multiple shifts followed by matching masks.

Important register groups visible in this range:

- MCIF writeback buffer state starts mid-series with buffer 2 and continues through buffers 3 and 4, including Y/C base-address and offset fields.
- MMHUBBUB fields define display-memory interface behavior: write-combine timeouts, SMU watermark-change handshake bits, memory power state/control, clock gating, and soft reset bits for VGAIF/WBIF blocks.
- Azalia/HDA fields define indirect stream/endpoint index/data windows, controller DMA controls, cyclic buffer sync, capabilities, CRC generators, codec root parameters, function power/reset controls, audio port connectivity, and per-block memory power state/control.
- DCHUBBUB fields define address translation/apertures, MMIO control, SDPIF security and MARC relocation windows, return-path DCC and memory-power controls, CRC capture, hubbub arbiter watermarks and QoS forcing, VTG selection, DCF clock control, and measurement counters.
- HUBP/HUBPREQ/HUBPRET fields define plane surface layout, tiling, viewport, request sizing, clock control, surface pitch/address/meta-address, flip synchronization and interrupts, VM aperture/context/protection-fault fields, TTU/QoS controls, prefetch/delivery timing parameters, memory power, line-read triggers, and vblank/read-line interrupts.
- Cursor fields define enable/mode/snoop/system/pitch/chunk settings, performance latency measurement selectors, surface address, size, position, hot spot, stereo offsets, destination offset, and cursor RAM power state/control.

## Control Flow

There is no executable control flow in this chunk. The practical control flow is deferred to external driver code that includes this header and combines these constants with register offsets from companion headers. In that external flow, callers typically:

1. Choose a register by symbolic name from a register-address header.
2. Compose field values using the `__SHIFT` and `_MASK` constants from this header.
3. Perform MMIO read/modify/write operations or table-driven initialization.
4. Poll or service status/interrupt bits represented by the same macro naming convention.

The chunk therefore controls behavior only indirectly: changing a shift or mask changes how external code encodes or decodes hardware register fields.

## State Represented

The macros describe persistent or sampled hardware state rather than in-memory software state. Major state classes visible here include:

- Writeback buffer addresses, offsets, luma/chroma sizes, watermark thresholds, p-state and self-refresh controls for MCIF writeback instance 1.
- MMHUBBUB/VGAIF/WBIF memory power states, forced power modes, clock-gating disables, soft resets, and outstanding transaction counters.
- Display perfmon counter configuration, counter state, counted-value selection, interrupt/ack/status bits, high/low counter values, and counter-value threshold/mask registers.
- HDA/Azalia stream and codec endpoint indirect register access state, controller DMA and ring-buffer controls, DTO parameters, payload capacities, CRC configuration/results, function power state, reset, subsystem ID response, and audio port connectivity.
- DCHUBBUB physical/virtual memory aperture boundaries, MARC base/relocation/length windows, pipe security levels, DCC configuration, CRC selection/results, arbiter watermarks, DRAM/self-refresh clock-change permissions, VTG controls, DCFCLK gating/control, and performance measurement windows.
- HUBP/HUBPREQ/HUBPRET surface geometry, tiling, viewport dimensions, physical/meta surface addresses, flip and frame-pacing state, current/earliest surface in-use addresses, VM context configuration and fault reporting, TTU/QoS timings, blanking and prefetch parameters, per-line delivery timings, memory-power state, read-line thresholds, vblank/read-line status and interrupt control.
- Cursor enable/mode, memory addressing, dimensions, location, stereo offsets, memory power, and latency-measurement state.

## Dependencies

This header chunk depends on external generated context not present in the range:

- Register address definitions with the same register names, usually from a companion `*_offset.h` or generated register header.
- Field helper macros or functions in AMD display code that accept `__SHIFT` and `_MASK` constants.
- Hardware documentation or generation scripts that define the authoritative bit layout for DCN 1.0 registers.
- Neighboring chunks of this same header for complete register families, especially where this range begins and ends inside multi-register groups.

There are no include directives or local type dependencies inside this chunk.

## Risks

- Because this is a hardware ABI surface, an incorrect shift or mask can silently program the wrong hardware bits, corrupt address programming, break power management, mis-handle interrupts, or report misleading status.
- Many fields are repeated with numeric suffixes, such as Azalia stream/endpoint instances, DCHUBBUB MARC windows, watermark sets A-D, VTG0-VTG5, and surface-check registers. Copy-generation drift in one instance would be difficult to notice by inspection.
- Several fields represent write-one-to-clear or handshake semantics by name, such as interrupt clear/ack/status and SMU watermark change request/ack fields. The macros do not encode access semantics, so external code must know whether a bit is read-only, write-one-to-clear, latched, or self-clearing.
- Address fields are split into low/high or LSB/MSB registers. Mis-pairing these constants with the wrong address register could create invalid GPU/physical addresses.
- The chunk includes power, clock, and reset controls. Accidental writes through a bad mask can disable required memories/clocks or reset active blocks.
- This range ends in the middle of the `DC_PERFMON8_PERFMON_CNTL` register definition, so any analysis limited to this chunk cannot validate that register's full shift/mask pair set.

## Unresolved Cross-Chunk References

- The first visible lines are `MCIF_WB1_MCIF_WB_BUF_2_ADDR_Y` macros without the preceding comment header in this chunk. Earlier lines likely contain the start of the MCIF_WB1 buffer-address series, including buffers 0-1 and possibly the comment for buffer 2.
- The MCIF writeback block is already in progress at line 7312 and should be merged with prior chunk context for the full MCIF_WB1 register family.
- The perfmon family continues across chunk boundaries. This chunk contains complete `DC_PERFMON5`, `DC_PERFMON6`, and `DC_PERFMON7` groups, then starts `DC_PERFMON8` but stops after `DC_PERFMON8_PERFMON_CNTL__PERFMON_CNTOFF_INT_ACK__SHIFT` at line 9959 before the matching masks and subsequent registers.
- Repeated generated structures imply similar later chunks for `HUBP1+`, `HUBPREQ1+`, `HUBPRET1+`, `CURSOR1+`, or later DC perfmon instances, but only instance 0 and the start of perfmon 8 are visible here.
