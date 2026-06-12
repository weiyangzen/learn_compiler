# Chunk Research: chunk_b7399d73fa56_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 13248-15466

## Scope

This chunk is a generated DCN 3.5.1 shift/mask header slice for AMD display-core registers. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts in the middle of the `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION` field set and continues through repeated HUBP/HUBPREQ/HUBPRET/cursor/performance-monitor definitions for display pipes 1, 2, and 3. It ends inside `CURSOR0_3_DMDATA_STATUS`, before that register's masks and the rest of cursor pipe 3 / `DC_PERFMON9` fields in the next chunk.

There are 2,219 `#define` lines in this range: 1,109 `__SHIFT` constants and 1,110 `_MASK` constants. The mask surplus is a chunk-boundary artifact because line 13248 begins after the first two shifts for `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION`.

## APIs And Data Defined

The public API surface is a dense set of preprocessor constants named:

- `<REGISTER>__<FIELD>__SHIFT`, holding bit positions.
- `<REGISTER>__<FIELD>_MASK`, holding the already-shifted bit mask.

Major visible register families:

- `HUBP1`, `HUBP2`, and `HUBP3` field definitions for surface configuration, address/tiling configuration, primary and secondary viewports, request-size configuration, `DCHUBP_CNTL`, HUBP clock control, VM page size, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3` field definitions for surface pitch, VMID, primary/secondary surface and metadata addresses, surface control, flip control, flip interrupts, in-use addresses, expansion mode, TTU/QoS timing, DMDATA VM control, VM system aperture, L1 TLB controls, blank/destination/prefetch timing, vblank/flip/nominal request parameters, per-line delivery, cursor request settings, and HUBPREQ memory power/status.
- `HUBPRET1`, `HUBPRET2`, and `HUBPRET3` field definitions for return-path control, return-path memory power/status, read-line windows, vblank/read-line interrupts, read-line values, and read-line status.
- `CURSOR0_1`, `CURSOR0_2`, and partial `CURSOR0_3` field definitions for cursor control, surface address, size, position, hot spot, stereo control, destination offset, cursor memory power/status, DMDATA address/control/QoS/status, and software DMDATA control/data.
- `DC_PERFMON7` and `DC_PERFMON8` complete counter/control/value field definitions in this range. `DC_PERFMON9` starts immediately after the requested range.

The definitions encode hardware bit layout. Examples of the semantic groups visible here include TMZ/DCC surface protection and compression bits, flip pending/lock/interrupt bits, TTU delivery and QoS fields, VM fault/underflow/done status bits, cursor mode/address/position fields, and performance-counter event, run, interrupt, and value-selection fields.

## Control Flow

There is no runtime control flow in this chunk. The constants affect later control flow indirectly when DCN 3.5.1 code builds register tables and uses MMIO helper macros.

The typical consuming flow is:

1. DCN 3.5.1 source includes `dcn_3_5_1_offset.h` and this `dcn_3_5_1_sh_mask.h`.
2. Register-list macros token-paste register and field names into `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` style expressions.
3. Resource initialization stores the resulting masks and shifts in per-block register metadata such as `hubp_shift` and `hubp_mask`.
4. HUBP, cursor, IRQ, DMUB, and hardware-sequencer code later calls register helpers such as `REG_UPDATE`, `REG_UPDATE_N`, `REG_GET`, and `REG_READ`, which use those masks/shifts to modify or decode MMIO fields.

Because consumers use generated token-pasted names, the macro names are as important as the numeric values.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data used to describe mutable hardware state.

State affected by consumers includes:

- HUBP viewport geometry, tiling, surface addresses, metadata addresses, pitch, VMID, and DCC/TMZ configuration.
- Flip/update-lock state, page-flip pending status, stereo flip behavior, triple-buffer controls, and flip interrupt status/clear/mask bits.
- Request scheduling and latency state: swath/PTE/meta chunk sizing, TTU delivery timing, QoS ramps, vblank/flip/nominal prefetch parameters, per-line delivery, and DRQ limits.
- VM and memory-management state: L1 TLB enable/mode bits, system aperture bounds, DMDATA VM fault/underflow/late/done status, and VM page size.
- Power-management state for HUBP, HUBPREQ, HUBPRET, cursor memory, and related clock-gating/status fields.
- Cursor state: enable, mode, request mode, magnification, pitch, TMZ, chunking, surface address, dimensions, position, hot spot, stereo offsets, and DMDATA software/hardware delivery.
- DC performance-monitor state for counters 7 and 8, including event selection, counter run/stop controls, interrupt ack/status, high/low counter values, and read selection.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header and initializes DCN 3.5.1 register masks/shifts. In the visible local context, `HUBP_MASK_SH_LIST_DCN35(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN35(_MASK)` populate `hubp_shift` and `hubp_mask`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c` includes this header for DCN 3.5.1 interrupt register field metadata.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c` includes this header and uses `DMUB_SF(reg, field)` with `FD_MASK`/`FD_SHIFT` to populate DMUB-visible field metadata.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; it supplies the register offsets and base indexes for the fields defined here.
- HUBP register-list and field-list macros are defined in neighboring display headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h` and `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn35/dcn35_hubp.h`.
- Runtime users are the shared AMD display register helpers and DCN HUBP/cursor/DMUB/IRQ/hardware-sequencer paths that interpret `struct dcn35_hubp2_shift`, `struct dcn35_hubp2_mask`, and related register metadata.

## Risks And Invariants

- Exact generated-register-map fidelity is the core invariant. Any changed shift or mask can silently program the wrong bits in MMIO registers.
- Every logical field normally appears as a shift/mask pair. Chunk-local validation must account for the requested range beginning and ending inside logical groups.
- Token-pasted names must remain exact. Renaming `HUBPREQ1_DCSURF_SURFACE_CONTROL__PRIMARY_SURFACE_DCC_EN_MASK`, for example, breaks consumers even if the value is unchanged.
- Repeated pipe instances must preserve instance prefixes. Copying `HUBPREQ1` values into `HUBPREQ2` or `HUBPREQ3` names, or mixing cursor instance prefixes, could compile while targeting the wrong plane's register table.
- Shift and mask must agree: the lowest set bit of a mask should match the corresponding `__SHIFT`, and field width must match the hardware specification.
- Status/clear/mask fields often share a register. Misidentifying a clear bit as a status bit, or vice versa, can produce sticky interrupts, missed page flips, or hidden underflow/fault conditions.
- Address-high fields commonly use 16-bit masks while low address fields use 32-bit masks. Wider or narrower masks would corrupt address programming.
- Performance-monitor blocks repeat a common layout. Counter state, ack/status, and high/low value fields must remain aligned across `DC_PERFMON7`, `DC_PERFMON8`, and later `DC_PERFMON9`.

## Unresolved Cross-Chunk References

- Lines before 13248 contain the beginning of `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION` and earlier pipe-1 `HUBP1_DCSURF_*` field definitions.
- Lines after 15466 contain the remaining `CURSOR0_3_DMDATA_STATUS` masks, `CURSOR0_3_DMDATA_SW_*` definitions, and the following `DC_PERFMON9` block.
- The corresponding register offsets and `_BASE_IDX` constants are in `dcn_3_5_1_offset.h`, outside this chunk.
- The actual code that writes or reads these fields is outside this generated header, mostly in DCN resource initialization, HUBP implementation, hardware sequencing, IRQ service, and DMUB register setup.
- Hardware semantics for numeric encodings, reset values, legal enum values, and write-one-to-clear behavior are not documented in this chunk; they must be inferred from AMD register specs or consuming driver code.
