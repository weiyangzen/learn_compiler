# Chunk Research: chunk_1f33a0407907_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 7532-10051

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header segment. It does not define functions, structs, or executable control flow. Its public API is a large set of C preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are intended to be consumed by AMDGPU/DCN register programming helpers that pack, unpack, read, write, poll, or test individual hardware register fields. The chunk spans several hardware blocks:

- Tail of DCN VM context register fields for contexts 8-15, plus default/fault registers.
- DC performance monitor instances 6, 7, and 8.
- HUBP instances 0, 1, and 2, including surface geometry, tiling, request sizing, clock, debug, and measurement controls.
- HUBPREQ instances 0 and 1, plus the start of HUBPREQ2, covering surface addresses, flip control, VM/TLB, TTU/QoS, DLG timing, cursor request settings, and memory power state fields.
- HUBPRET instances 0 and 1, covering DET/crossbar, memory power, read-line, and interrupt state fields.
- Cursor blocks `CURSOR0_0` and `CURSOR0_1`, including cursor image address, geometry, stereo, memory power, and DMDATA fields.

## APIs And Macro Families

The macros in this range provide bit positions and masks only. Each register comment line marks the register name, followed by paired `__SHIFT` and `_MASK` constants for its fields. Drivers can combine a field value with `SHIFT` and `MASK`, or use common register-helper macros, without hard-coding numeric bit positions.

The DCN VM macros at the start cover:

- `DCN_VM_CONTEXT8_*` through `DCN_VM_CONTEXT15_*`: page table base, start, end, page-table depth, and page-table block size fields. Context 8 is partial at this chunk boundary: the chunk starts at `DCN_VM_CONTEXT8_PAGE_TABLE_BASE_ADDR_LO32`, so the context 8 control and base high-register fields are outside this chunk.
- `DCN_VM_DEFAULT_ADDR_MSB/LSB`: default VM address and attributes such as SPA and snoop bits.
- `DCN_VM_FAULT_CNTL`, `DCN_VM_FAULT_STATUS`, `DCN_VM_FAULT_ADDR_MSB/LSB`: fault clear, status mode, interrupt enable, fault disable, VMID, table-level, pipe, and fault-address fields.

The `DC_PERFMON6`, `DC_PERFMON7`, and `DC_PERFMON8` families repeat the same performance-counter layout for different monitor instances:

- `PERFCOUNTER_CNTL` and `PERFCOUNTER_CNTL2`: counter mode, source selection, clear, state, windowing, and other monitor-control fields.
- `PERFCOUNTER_STATE`: wider status snapshot fields for counter state and trigger/window state.
- `PERFMON_CNTL` and `PERFMON_CNTL2`: global monitor enable, clear, mode, and event-control fields.
- `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`: counter value, interrupt, high/low value fields.

The `HUBP0`, `HUBP1`, and `HUBP2` blocks define the plane-side front-end state:

- `DCSURF_SURFACE_CONFIG`, `DCSURF_ADDR_CONFIG`, and `DCSURF_TILING_CONFIG` describe surface format, rotation, swizzle mode, pipe interleave, compressed fragments, packers, meta-linear mode, and alignment fields.
- Primary/secondary viewport start and dimension registers define X/Y start, width, and height for luma and chroma variants.
- `DCHUBP_REQ_SIZE_CONFIG` and `_C` describe swath height, PTE row height, chunk sizing, meta chunk sizing, DPTE group size, and VM group size. Chroma variants omit `VM_GROUP_SIZE`.
- `DCHUBP_CNTL` exposes blanking, soft reset, VTG selection, outstanding request status, stop-data-during-VM behavior, unbounded requests, segment allocation errors, TTU controls, timeout fields, interrupt enable, underflow status, and clear bits.
- `HUBP_CLK_CNTL` controls clock enable/gating and clock-on status for DISPCLK, DPPCLK, and DCFCLK domains.
- `DCHUBP_VMPG_CONFIG`, `HUBPREQ_DEBUG_DB`, `HUBPREQ_DEBUG`, and measurement-window controls provide VM page sizing, debug views, and DCFCLK/DPPCLK performance-window fields.

The `HUBPREQ0` and `HUBPREQ1` blocks are complete repetitions in this chunk. They define:

- Pitch and VMID settings.
- Primary/secondary luma and chroma surface addresses, high address parts, metadata addresses, and high metadata address parts.
- `DCSURF_SURFACE_CONTROL` bits for TMZ and DCC enable/independent-block configuration for primary/secondary and metadata surfaces.
- Flip programming fields in `DCSURF_FLIP_CONTROL`, `DCSURF_FLIP_CONTROL2`, and `DCSURF_SURFACE_FLIP_INTERRUPT`, including update lock, flip type, vupdate skip, pending status, stereo-sync behavior, pending delay, triple buffering, interrupt masks/types/clears/status.
- In-use and earliest-in-use address snapshots, including VMID fields in high-address registers.
- `DCN_EXPANSION_MODE`, `DCN_TTU_QOS_WM`, `DCN_GLOBAL_TTU_CNTL`, per-surface/per-cursor TTU controls, and QoS ramp/fixed-level fields.
- DMDATA VM fields, system aperture low/high, and L1 TLB controls.
- Timing and delivery fields for blank offsets, destination dimensions, prefetch, vblank, flip, nominal PTE/meta timing, per-line delivery, cursor delivery adjustment, reference-to-pixel frequency conversion, and DRQ delta limit.
- HUBPREQ memory power force/disable/status fields for DPTE, MPTE, meta, and PDE memories.

The `HUBPREQ2` block begins near the end and is incomplete in this chunk. Lines 9992-10051 include pitch, VMID, and the primary/secondary luma/chroma surface and metadata address registers through the `SECONDARY_META_SURFACE_ADDRESS_HIGH_C__SHIFT` definition. The matching mask for that field, and all later HUBPREQ2 surface-control/flip/timing fields, are in the next chunk.

The `HUBPRET0` and `HUBPRET1` blocks define the return/read side:

- `HUBPRET_CONTROL` fields for DET buffer plane base, pack conversion disable, and channel crossbar sources for alpha/Y/Cb/Cr.
- Memory power control/status fields for DMROB and PIXCDC memories.
- Read-line control, read-line interval/window registers, current/snapshot read-line value, and inside/outside/vblank status bits.
- Interrupt mask/type/clear/status fields for pipe vblank and read-line 0/1 events.

The cursor blocks `CURSOR0_0` and `CURSOR0_1` repeat the same layout:

- Cursor enable, request mode, 2x magnify, mode, TMZ, pitch, rotation/mirroring bypass, lines-per-chunk, and performance latency measurement fields.
- Cursor surface address low/high, height/width, position, hot spot, stereo offsets, destination offset, and cursor memory power control/status.
- DMDATA address, TMZ, update/repeat/mode/size, QoS, underflow/done status, software DMDATA control, and software data payload fields.

## Control Flow

There is no executable control flow in this chunk. The effective runtime flow is external:

1. DCN driver code selects a register address from the paired register-offset headers or generated register lists.
2. It uses the `__SHIFT` and `_MASK` constants from this header to compose or decode a 32-bit hardware register value.
3. Register writes configure display VM contexts, HUBP/HUBPREQ/HUBPRET pipe state, cursor state, or performance counters.
4. Register reads use these constants to extract status bits such as fault status, no-outstanding-request, flip pending, in-use address snapshots, underflow, timeout, memory-power state, read-line state, and DMDATA completion.

Because the constants are pure preprocessor definitions, compile-time dependencies matter more than call order. Runtime sequencing requirements are imposed by the DCN hardware programming model and the caller-side driver code, not by this file.

## State Represented

The chunk maps many independent hardware state domains:

- VM state: page-table base/start/end per VM context 8-15, default address, VM fault controls/status, fault address, aperture boundaries, and HUBPREQ L1 TLB options.
- Surface memory state: pitch, tiling, address layout, surface and meta addresses, TMZ, DCC, in-use address snapshots, and earliest-in-use snapshots.
- Display timing/request state: viewport, blanking, destination, prefetch, vblank, flip, nominal, per-line delivery, TTU, QoS, swath/chunk/group sizing, and cursor delivery adjustments.
- Pipe control/status: HUBP blanking, soft reset, VTG select, outstanding request status, timeout and underflow status/clears, and stop-data behavior during VM.
- Power state: memory power force/disable/status fields for HUBPREQ, HUBPRET, and cursor memories, plus HUBP clock gates/enables/status bits.
- Event/interrupt state: VM fault interrupts, surface flip interrupts, HUBPRET read-line/vblank interrupts, and performance monitor interrupts/counter states.
- Cursor/DMDATA state: cursor enable/mode/address/geometry/stereo, DMDATA address/control/QoS/status, and DMDATA software path state.

## Dependencies

This file depends on the convention that generated register field names match the corresponding generated register address names elsewhere in the AMD DCN headers. This chunk alone does not include register addresses, enumerated field meanings, or helper functions.

Likely direct consumers are AMD DCN display driver components that include `dcn_3_1_5_sh_mask.h` together with the matching offset/header files and access these constants through macros such as field set/get wrappers. The stable pairing between `_SHIFT` and `_MASK` names is the API contract.

The repeated per-instance macro families depend on identical field layouts across pipe instances. For example, `HUBPREQ0_*` and `HUBPREQ1_*` are structurally identical in this chunk, while `HUBPREQ2_*` begins the same pattern but is cut off by the chunk boundary.

## Risks And Edge Cases

- Chunk-boundary incompleteness: the range starts in the middle of `DCN_VM_CONTEXT8` and ends before the mask for `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C`. Any merged report must combine adjacent chunks before claiming complete per-file coverage.
- Generated-copy risk: repeated instances are easy to treat as interchangeable, but a single shifted bit or omitted field in one instance can break a specific display pipe. Consumers should not infer missing `HUBPREQ2` fields from this chunk alone.
- Register-pair risk: high/low address registers expose only the bitfield layout. Correct programming requires external sequencing and address alignment rules not visible here.
- Status/clear risk: many fields are status and clear bits in the same control area, such as VM fault clear, flip interrupt clear, timeout clear, underflow clear, and DMDATA underflow clear. Caller code must respect hardware write-one-to-clear or latch semantics from the register spec; this header only exposes bit positions.
- Security/memory risk: TMZ, VMID, VM aperture, TLB, default address, fault-disable, and system-access fields are security-sensitive. Incorrect masks or caller values could expose wrong memory or suppress fault reporting.
- Timing/QoS risk: TTU, prefetch, vblank, flip, nominal, per-line delivery, and QoS fields influence underflow and latency behavior. The header gives widths but not units or valid ranges.
- Clock/power risk: HUBP clock gates and memory power force/disable fields can affect register visibility and request processing. Sequencing constraints are external.

## Unresolved Cross-Chunk References

- Previous chunk should contain the beginning of the VM context register series, including earlier contexts and likely the missing `DCN_VM_CONTEXT8_CNTL` and `DCN_VM_CONTEXT8_PAGE_TABLE_BASE_ADDR_HI32` fields.
- Next chunk should continue `HUBPREQ2`, beginning with the missing `_MASK` for `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C` and then the rest of the HUBPREQ2 surface-control, flip, TTU/QoS, VM, timing, memory-power, HUBPRET2, cursor, and later per-pipe register families.
- Register address definitions, generated include guards, and any aliases are outside this line range and must be reviewed in adjacent chunks or paired headers before determining complete exported API coverage.
