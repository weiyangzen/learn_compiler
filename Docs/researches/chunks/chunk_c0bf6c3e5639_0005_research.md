# Chunk Research: chunk_c0bf6c3e5639_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 9960-12476

## Scope

This chunk is a contiguous slice of AMD DCN 1.0 generated register field metadata. It is not executable C; its API is a large set of preprocessor constants that name register bit positions and bit masks:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The chunk starts in the middle of the `DC_PERFMON8_PERFMON_CNTL` field-mask group, then covers most of the generated display hub pipe metadata for instances 1, 2, and 3: `HUBP*`, `HUBPREQ*`, `HUBPRET*`, `CURSOR*`, and per-pipe `DC_PERFMON*` blocks. It ends in the middle of `CURSOR3_CURSOR_CONTROL`.

## APIs And Data Contracts

- `DC_PERFMON8`, `DC_PERFMON9`, and `DC_PERFMON10` macros define performance-counter/event-selection fields, counter state fields for counters 0-7, perfmon run/clock/interrupt controls, latched high/low counter values, and counter overflow/status/ack fields. `DC_PERFMON8` is only partial in this chunk; `DC_PERFMON9` and `DC_PERFMON10` are complete visible perfmon blocks.
- `HUBP1`, `HUBP2`, and `HUBP3` macros define hub pipe surface format/configuration fields: pixel format, rotation, horizontal mirroring, address tiling geometry, viewport starts/dimensions for luma/chroma and primary/secondary surfaces, request sizing, blank/disable/underflow state, clock controls, VMPG/debug, and DCFCLK/DPPCLK measurement windows.
- `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3` macros define request-side plane programming fields: pitches, primary/secondary luma/chroma surface addresses, meta-surface addresses, TMZ/VMID/stereo surface control, flip control/status/interrupts, frame pacing, current and earliest in-use addresses, DCC/expansion modes, TTU/QoS parameters, VM aperture/context registers, destination geometry, prefetch/vblank/nominal timing parameters, per-line delivery timing, cursor request timing, ref-to-pixel frequency ratio, and request memory power control/status.
- `HUBPRET1`, `HUBPRET2`, and `HUBPRET3` macros define return-side DET buffer packing/crossbar fields, DET memory power state, read-line control windows, read-line interrupt mask/type/clear/status fields, current/snapshot read line values, and read-line/vblank inside/outside status bits.
- `CURSOR1` and `CURSOR2` macros define complete cursor control blocks: enable/mode/snoop/system/pitch/rotation-mirror bypass/lines-per-chunk/perfmon latency fields, surface address high/low, size, position, hot spot, stereo offsets, destination offset, and cursor memory power control/status. `CURSOR3` starts here but only includes `CURSOR_CONTROL` through `CURSOR_LINES_PER_CHUNK_MASK`.

These constants are consumed as register access metadata. DCN hubp code maps instance registers with macros such as `HUBP_REG_LIST_DCN10(id)` and maps shifts/masks with `HUBP_MASK_SH_LIST_DCN10(__SHIFT)` / `HUBP_MASK_SH_LIST_DCN10(_MASK)`, then register helpers use those tables in `REG_UPDATE`, `REG_GET`, and related operations.

## Control Flow And Structure

There is no runtime control flow in this header. Structure is generated and block ordered:

- Lines 9960-10020 finish the visible tail of the `dce_dc_dcbubp0...dcperfmon`-style `DC_PERFMON8` data from the previous chunk.
- Lines 10023-10763 describe hub pipe 1: `HUBP1` core surface/register controls, `HUBPREQ1` request/VM/timing controls, `HUBPRET1` return/read-line controls, and `CURSOR1`.
- Lines 10764-10899 describe the hub pipe 1 performance monitor as `DC_PERFMON9`.
- Lines 10902-11642 repeat the same `HUBP2`/`HUBPREQ2`/`HUBPRET2`/`CURSOR2` shape for pipe 2.
- Lines 11643-11778 describe the pipe 2 performance monitor as `DC_PERFMON10`.
- Lines 11781-12458 repeat the same core/request/return shape for pipe 3, ending just before the full cursor3 block.
- Lines 12459-12476 begin `CURSOR3_CURSOR_CONTROL` and stop before the remaining cursor3 address/size/position/power macros.

The repeated instance pattern is the important control-flow substitute: higher-level DC code can use common hubp logic while selecting different per-instance register addresses and identical field names.

## State And Invariants

- Every hardware field normally appears as a pair: one `__SHIFT` value and one `_MASK` value. This pairing is complete for most register groups in the chunk, but the chunk boundaries split `DC_PERFMON8_PERFMON_CNTL` at the start and `CURSOR3_CURSOR_CONTROL` at the end.
- Masks are 32-bit literal values with an `L` suffix. Shift values are hexadecimal bit offsets. The field width is implied by the mask, not by a separate width constant.
- Register families are instance-specialized by numeric prefixes/suffixes. For example, `HUBPREQ1_DCSURF_FLIP_CONTROL__SURFACE_FLIP_PENDING_MASK`, `HUBPREQ2_...`, and `HUBPREQ3_...` carry the same semantic field for different hardware pipes.
- Surface-address programming splits 64-bit GPU addresses into low and high register fields. Luma/chroma and primary/secondary surfaces each have separate surface and meta-surface address definitions.
- VM state in each `HUBPREQ*` block centers on context 0: system aperture bounds/default address, protection fault default/fault addresses, page-table base/start/end, fault/status bits, and L1 TLB control.
- Power-related state is represented in several places: hub pipe clock gating controls, request-side DPTE/MPTE/meta memory power controls/status, return-side DET memory power controls/status, and cursor ROB memory power controls/status.
- Interrupt and acknowledgement fields are explicit stateful hardware interfaces: flip interrupts, perf counter interrupts, read-line/vblank interrupts, status bits, clear bits, and ack bits must be written/read with the semantics expected by the register helper code.

## Dependencies

- This header depends on the matching DCN 1.0 register-address header (`dcn_1_0_offset.h`) and on generated register naming consistency. The shift/mask constants are only useful when paired with the corresponding register offsets.
- It is included by DCN 1.0 display resource and interrupt code, including `dcn10_resource.c` and `irq_service_dcn10.c`. The hub pipe data is used through `dcn10_hubp.h` field-list macros and `dcn10_hubp.c` register operations.
- The common hubp abstraction in `display/dc/inc/hw/hubp.h` supplies the functional contract that these fields support: surface setup, viewport programming, surface flip/address programming, VM programming, cursor programming, blanking, and disconnect/reset behavior.
- Hardware-specific semantic dependencies are external to this chunk: pixel-format enumerations, tiling/swizzle meanings, VMID/TMZ policy, DCC/meta-surface layout, TTU/QoS calculations, and interrupt source routing all live in other display code or hardware documentation.
- The generated masks must stay aligned with the corresponding `_SHIFT` values used to populate `struct dcn_hubp_shift` and `struct dcn_hubp_mask`; a mismatch silently corrupts register read-modify-write behavior.

## Risks

- Chunk-boundary risk: the chunk starts after the `DC_PERFMON8_PERFMON_CNTL` shift definitions and ends before completing `CURSOR3_CURSOR_CONTROL`; a reader cannot validate those split register groups from this chunk alone.
- Generated-header drift risk: these constants are hardware ABI data. Manual edits or regeneration from a mismatched register database can compile cleanly while programming incorrect bits.
- Instance-copy risk: `HUBP1/2/3`, `HUBPREQ1/2/3`, `HUBPRET1/2/3`, and `CURSOR1/2/3` are nearly identical. Copy/paste or generator errors can be hard to spot because names differ only by instance number.
- Register-helper risk: callers often pass semantic field names to macros that use these shift/mask tables. A wrong mask can affect adjacent fields in the same register, especially dense controls such as `DCSURF_FLIP_CONTROL`, `HUBPREQ_MEM_PWR_CTRL`, `HUBPRET_INTERRUPT`, and `CURSOR_CONTROL`.
- State sequencing risk: many fields represent hardware state machines or event latches. Flip pending/clear/status, underflow clear/status, perfmon ack/status, VM fault status, and read-line interrupt clear/status fields require correct ordering outside this header.
- Address-programming risk: low/high address fields, meta/non-meta surfaces, and luma/chroma variants must be updated consistently. Partial updates could point a plane at stale or mismatched memory.
- Naming typo risk: several generated register comments use `SETTINS` rather than `SETTINGS`; consumers must use the exact generated macro names.

## Unresolved Cross-Chunk References

- The beginning of the `DC_PERFMON8` block, including `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, and the `DC_PERFMON8_PERFMON_CNTL` shift definitions, is in the previous chunk.
- The rest of `CURSOR3`, including the remaining `CURSOR3_CURSOR_CONTROL` perfmon latency masks and surface address, size, position, hot spot, stereo, destination offset, and cursor memory power registers, is in the following chunk.
- The following `DC_PERFMON11` block for pipe 3 perfmon starts after the cursor3 block and is outside this range.
- The register offset definitions, enum values for fields such as pixel format/rotation/tiling, and the generated source database for this header are not visible in this chunk.
- Runtime behavior for programming these fields is in hubp/resource/interrupt implementation files rather than this generated header; this chunk only exposes the bitfield contract.
