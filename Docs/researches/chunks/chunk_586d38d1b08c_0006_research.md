# Chunk Research: chunk_586d38d1b08c_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 12332-14832

## Scope

This chunk is a generated register field header slice for AMD DCN 2.0 display hardware. It exports preprocessor constants only: each register field has a `__SHIFT` macro and a matching `MASK` macro, with names encoding the hardware instance, register, and field. There are no C functions, structs, enums, includes, or runtime statements in this range.

The slice contains 2,106 `#define` entries. It begins in the middle of the `DC_PERFMON9_PERFCOUNTER_STATE` register definition and ends in the middle of `HUBP5_DCHUBP_CNTL`, so both boundary blocks depend on adjacent chunks for the full register field set.

## API Surface

The exported API is the macro namespace consumed by AMDGPU DC display register access code, usually through generated register helper tables and macros that combine register addresses from companion headers with field masks and shifts from this file.

Major macro families visible in this chunk:

- `DC_PERFMON9_*`, `DC_PERFMON10_*`, and `DC_PERFMON11_*`: display perfmon/perfcounter fields for counter control, counted value type, state selection, interrupt status/acknowledge, high/low counter values, and read selection.
- `HUBPXFC2_*`, `HUBPXFC3_*`, and `HUBPXFC4_*`: hubp XFC fields for enable bits, pixel/chunk format, XBUF read base/pitch, transfer and precharge delays, prefetch and underflow watermarks, underflow/lost-command status, slave VTG/scaler settings, and MPC destination placement.
- `HUBP3_*`, `HUBP4_*`, and the start of `HUBP5_*`: hubp surface configuration fields for pixel format, rotation, mirroring, address/tiling configuration, primary and secondary viewport coordinates for luma/chroma planes, request-size configuration, blank/disable/underflow control, clock gating/status, VM page size, debug, and DCFCLK/DPPCLK measurement windows.
- `HUBPREQ3_*` and `HUBPREQ4_*`: hub request fields for pitch, VMID, primary/secondary luma and chroma surface addresses, metadata addresses, DCC/TMZ surface controls, flip locking and pending state, queue and frame pacing state, flip interrupts, in-use and earliest-in-use addresses, request expansion modes, TTU/QoS programming, VM apertures and page table addresses, fault defaults, L1 TLB control, blank offsets, destination dimensions, prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor request settings, and hubpreq memory power state.
- `HUBPRET3_*` and `HUBPRET4_*`: hub return fields for DET buffer base, component crossbar source selection, memory power controls/status, read-line control/status, vblank/read-line interrupt masks/types/clears/status, and read-line snapshots.
- `CURSOR0_3_*` and `CURSOR0_4_*`: cursor and DMDATA fields for cursor enable/mode/TMZ/snoop/system/pitch/chunking, cursor address/size/position/hot spot/stereo/destination offset, cursor memory power, DMDATA address/security attributes, update/repeat/mode/size, QoS, underflow status, and software DMDATA payload.

## Control Flow

There is no executable control flow in this chunk. The effective control behavior is declarative: downstream driver code selects a register field macro, shifts an input value by the `__SHIFT` value, applies the corresponding mask, and writes or reads hardware MMIO registers. Status and clear fields imply hardware-side control semantics, such as acknowledging perfmon interrupts, clearing XFC underflow, clearing hubp timeout/underflow status, purging queues, and clearing surface flip/vblank/read-line interrupts.

The repeated instance pattern is important: instance suffixes `3` and `4` usually expose nearly identical field layouts for parallel HUBP/HUBPREQ/HUBPRET/CURSOR/DCF perfmon blocks. The `HUBP5` block starts near the end and is incomplete in this chunk.

## State Represented

The macros represent hardware register state rather than software state. Visible state categories include:

- Surface state: pixel format, tiling, address config, pitches, primary/secondary luma and chroma surface addresses, metadata addresses, DCC enable flags, TMZ/security bits, and in-use/earliest-in-use tracking.
- Timing and fetch state: viewport dimensions, swath/chunk/meta chunk sizing, TTU/QoS thresholds, prefetch, vblank, flip, nominal, per-line delivery, reference-to-pixel frequency conversion, and destination deltas.
- Control/status state: hubp blank/disable/timeout/underflow flags, queue enable/purge/status, flip pending/interrupt/status, XFC underflow/lost command status, perfmon counter activity and interrupt status, and read-line/vblank status.
- Power state: hubpreq memories, hubpret DET/DMROB/PIXCDC memories, cursor CROB memory, and clock gating/status fields.
- VM state: VMID, system aperture bounds/defaults, protection fault defaults, context0 page table base/start/end, L1 TLB controls, and page-table TMZ bits.

## Dependencies

This header slice depends on the broader generated DCN register header set:

- Register address macros for these same registers are expected in companion `dcn_2_0_0_offset.h` or related generated offset headers.
- Driver code depends on exact macro names and bit layouts when using field helpers such as mask/shift composition macros in AMDGPU DC code.
- The chunk's naming scheme depends on the generated address block hierarchy in comments, for example `dce_dc_dcbubp3_dispdec_hubpreq_dispdec`.
- It implicitly depends on hardware documentation or generation scripts as the source of truth; there is no local validation logic in this file.

## Risks

- A wrong mask or shift silently corrupts MMIO programming. Many fields control memory addresses, security/TMZ state, page-table state, interrupts, power gating, and fetch timing, so small transcription errors can cause display corruption, GPU faults, hangs, or security attribute mismatches.
- The file is highly repetitive across instances. Copy/paste or generator drift could leave one instance inconsistent with another even when the hardware layout should match.
- Some field names are unusual or typo-prone, such as `SURFACE_INUSE_RAED_NO_LATCH`; downstream code may depend on the exact generated spelling.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` use long integer suffixes. Consumers must handle signedness and width carefully in expressions.
- Boundary incompleteness matters: this chunk starts after the first `DC_PERFMON9_PERFCOUNTER_STATE` fields and ends before the remaining `HUBP5_DCHUBP_CNTL` fields, so a reviewer must not treat the first or last register groups as complete from this chunk alone.

## Unresolved Cross-Chunk References

- The opening `DC_PERFMON9_PERFCOUNTER_STATE` block is missing its earlier `CNT0`, `STATE_SEL0`, `CNT1`, and related initial fields from the previous chunk.
- The larger `DC_PERFMON9` perfmon family begins before this range; register address definitions and earlier counter control fields must be resolved in previous chunks and companion headers.
- `HUBP5_DCHUBP_CNTL` continues after line 14832 with the remaining masks for `HUBP_IN_BLANK`, `HUBP_VTG_SEL`, timeout, interrupt, and underflow fields.
- The rest of instance 5 blocks, likely `HUBP5` clock/debug/measure, `HUBPREQ5`, `HUBPRET5`, cursor, perfmon, and XFC families, are outside this chunk.
- Actual consumers that map these macros into `struct` register lists or `SFR_FIELD`/`REG_FIELD` helper invocations are outside this header slice.
