# Chunk Research: chunk_9d2af1cd2fa5_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 27329-30062

## Scope

This chunk is a generated-style slice of the AMD GC 11.0.0 shift/mask register header. It contains C preprocessor constants only: no functions, structs, enums, include directives, executable statements, or preprocessor conditionals are visible in this range.

The visible range contains 2,084 `#define` lines, split evenly between 1,042 `__SHIFT` macros and 1,042 `_MASK` macros. There are 632 visible register comment headers plus generated `addressBlock` comments for `gc_cprs64dec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, `gc_gl1hdec`, and `gc_perfddec`.

The chunk starts inside the `PA_SC_SCREEN_EXTENT_MIN_1` register group: the comment header for that group is immediately before line 27329, while both field shift and mask definitions are inside this chunk. The chunk ends cleanly after `GE2_DIST_PERFCOUNTER1_HI`; later `GE2_DIST_PERFCOUNTER2_*` definitions continue after line 30062.

## APIs And Data Defined

The exported API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field in a 32-bit GC register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field in the register value.

Consumers combine these macros with matching register offset/base-index macros from the GC 11.0.0 offset headers and AMDGPU register helper macros to compose MMIO read, write, poll, and read-modify-write values.

Major visible register families before the first address-block marker:

- PA screen/trap fields: `PA_SC_SCREEN_EXTENT_MIN_1`, `PA_SC_SCREEN_EXTENT_MAX_1`, `PA_SC_P3D_TRAP_SCREEN_*`, `PA_SC_HP3D_TRAP_SCREEN_*`, and `PA_SC_TRAP_SCREEN_*`. These define packed X/Y extents, trap-screen coordinates, occurrence/count counters, and HV pre-shader enable/force bits.
- SQ/SQC tracing and cache control: `SQ_THREAD_TRACE_USERDATA_0` through `_7` expose 32-bit user data fields, and `SQC_CACHES` defines instruction/data target bits, invalidate request, and completion status.
- Texture/DB/GDS early state: `TA_CS_BC_BASE_ADDR(_HI)`, `DB_OCCLUSION_COUNT0..3_LOW/HI`, GDS read/write address/data/burst registers, `GDS_WRITE_COMPLETE`, and GDS atomic operation registers. These include full-width data/count fields plus atomic control fields such as `AINC`, `DMODE`, base/size/offset, operation code, source/readback data, and completion bits.
- GDS synchronization and ordered-append resources: `GDS_GWS_RESOURCE_CNTL`, `GDS_GWS_RESOURCE`, `GDS_GWS_RESOURCE_CNT`, `GDS_OA_CNTL`, `GDS_OA_COUNTER`, `GDS_OA_ADDRESS`, `GDS_OA_INCDEC`, and `GDS_OA_RING_SIZE`. The resource fields describe flags, counters, type/dedicated/release-all bits, head queue metadata, valid/flag/halted state, indexed resource selection, DS address fields, crawler metadata, no-alloc, enable, and increment/decrement controls.
- Streamout and geometry-shader GDS counters: `GDS_STRMOUT_DWORDS_WRITTEN_0..3`, `GDS_GS_0..3`, and streamout primitives-needed/written low/high pairs for streams 0 through 3.
- SPI configuration: `SPI_CONFIG_CNTL`, `SPI_CONFIG_CNTL_1`, `SPI_CONFIG_CNTL_2`, `SPI_WAVE_LIMIT_CNTL`, `SPI_GS_THROTTLE_CNTL1`, `SPI_GS_THROTTLE_CNTL2`, `SPI_ATTRIBUTE_RING_BASE`, and `SPI_ATTRIBUTE_RING_SIZE`. Fields cover priority ordering, SQG event enables, arbitration LRU controls, vertex/primitive/group timeout controls, power-save disables, context-save wait overhead, per-stage wait-disable bits, wave granularity, GS throttling thresholds/penalties, and attribute-ring memory size/cache policy.

The `gc_cprs64dec` address block defines command-processor RS64/MES/MEC/GFX fields:

- MES program/control state: `CP_MES_PRGRM_CNTR_START`, interrupt routine/mtvec registers, `CP_MES_CNTL`, pipe priority counts, per-pipe priorities, header dump, interrupt enable/pending/status registers, scratch index/data, instruction pointer, machine status/exception/cause/bad-address/IP/cycle/time/instret/ID registers, IC/DC cache operation controls, process quantum controls, doorbell controls 1-6, GP0-GP9 low/high pairs, local data/instruction/scratch base/mask/aperture fields, performance event selection, and interrupt data 16-31.
- MES DC aperture tables: `CP_MES_DC_APERTURE0..15_BASE`, `_MASK`, and `_CNTL` groups. Each control group carries VMID and bypass-mode fields.
- MEC RS64 equivalents: `CP_MEC_RS64_PRGRM_CNTR_START`, mtvec/ISA/control/interrupt registers, MIE/MIP, DC base/op controls, timer compare, GP0-GP9 pairs, local base/mask/aperture fields, perfcount/pending interrupt, interrupt data 16-31, and `CP_MEC_DC_APERTURE0..15_*` definitions.
- CPC/GFX RS64 controls: `CP_CPC_IC_OP_CNTL`, `CP_GFX_CNTL`, GFX RS64 interrupt/enable registers, DC base/op controls, local data/instruction/scratch aperture fields, perfcount controls, MIP and MTIMECMP pairs for two GFX RS64 instances, GP register sets, instruction pointers, pending interrupts, and two banks of `CP_GFX_RS64_DC_APERTURE0..15_BASE/MASK/CNTL` definitions ending with `CP_GFX_RS64_INTERRUPT1`.

The cache/fabric address blocks define:

- `gc_gl1dec`: GL1 burst mask/status, foreground-clock-gating override fields, `GL1C_STATUS`, GL1C UTCL0 control/status/retry fields. These cover FIFO busy/full indicators, GL2 VC stalls, pending request counts, tag stalls/busy/evict/request state, GPUVM/response/fault/client/VMID invalidation controls, forced miss/in-order behavior, cache/FIFO depth reduction, snoop/burst/big-page controls, and fault/retry/PRT status.
- `gc_chdec`: channel arbitration, burst, credits, client-free delay, repeater FGCG override, VC5 enable, `CHC_CTRL`/`CHC_STATUS`, and `CHCG_CTRL`/`CHCG_STATUS`. These fields describe memory-pipe count, UC IO write path, perf-counter override, burst gathering disables, GL2 request/data credits, buffer depth, repeater clock gating, status counters, busy/stall indicators, and channel fabric debug/status.
- `gc_gl2dec`: L2/GL2 controls including `GL2C_CTRL`, `GL2C_CTRL2`, address-match mask/size, writeback/invalidate and soft reset controls, cache-management controls/stall, `GL2C_CTRL3`, load-balance counter controls/data/selectors, `GL2C_CTRL4`, discard-stall controls, and GL2A address-match/priority/response-throttle fields. The larger control registers include many policy, arbitration, metadata, clock-gating, flush, invalidate, stall, NACK, writeback, and performance/debug bits.
- `gc_gl1hdec`: GL1H arbitration, GL1 request credits, burst mask/control, and busy/illegal-request status.
- `gc_perfddec`: performance counter low/high data fields for CPG, CPC, CPF, GRBM, per-SE GRBM counters SE0-SE6, GE1 counters 0-3, and the first two GE2 distribution counter pairs visible through `GE2_DIST_PERFCOUNTER1_HI`. Latency-stat data fields for CPF/CPG/CPC are also present.

## Control Flow

There is no runtime control flow in this chunk. It is a flat generated macro list.

The only meaningful order is register-map order:

1. Continue a prior address block with PA/SQ/SQC/TA/DB/GDS/SPI register field definitions.
2. Enter `gc_cprs64dec` and define MES, MEC, CPC, and GFX RS64 command-processor bitfields.
3. Enter GL1, channel, GL2, GL1H, and performance-counter address blocks.
4. End within the performance-counter block after `GE2_DIST_PERFCOUNTER1_HI`.

Runtime sequencing, such as invalidating caches, resetting MES/MEC/GFX pipes, programming apertures, enabling doorbells, polling busy/status bits, or sampling performance counters, is implemented by consuming AMDGPU driver code outside this header.

## State And Data Effects

The chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver structures, take locks, or issue hardware commands.

The constants describe hardware state that other code may manipulate:

- PA/SQ/GDS/SPI state for screen extents/traps, shader thread trace user data, SQC cache invalidation, occlusion counts, GDS read/write/atomic operations, GWS/OA resources, streamout counters, and SPI shader/attribute-ring policy.
- RS64 command-processor state for program counters, interrupt vectors, machine-status/exception registers, local apertures, scratch registers, doorbells, GP registers, cache invalidation/priming, process quantum timers, interrupt data, and per-aperture VMID/bypass mapping.
- GL1/CH/GL2 cache-fabric state for arbitration, credits, burst behavior, clock gating, GPUVM/UTCL0 controls, status/stall reporting, invalidation/writeback/reset controls, address matching, response throttling, and performance/debug counters.
- Performance-counter readback state for command processor, GRBM, shader-engine, GE1, and GE2 distribution counters.

Most fields are packed into 32-bit registers. Many registers are full-width data/counter fields with `0xFFFFFFFFL` masks; others combine several single-bit control/status fields and multi-bit values. Consumers must preserve unrelated bits when modifying a field and must use the matching shift/mask pair for the exact ASIC generation.

## Dependencies

- The matching GC 11.0.0 register offset/base-index header, typically `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`, is required to map these field layouts to concrete register addresses.
- AMDGPU register helper layers depend on the generated naming convention and token-paste `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names when building read/write masks.
- The semantic meaning of access direction, reset values, legal enum values, reserved-bit handling, self-clearing behavior, and polling requirements depends on AMD's hardware register database and on consuming AMDGPU code. This shift/mask header alone exposes bit positions, not full register semantics.
- RS64/MES/MEC/GFX fields depend on command-processor firmware and driver initialization flows that program program counters, interrupts, doorbells, apertures, and cache controls.
- GL1/CH/GL2 fields depend on GC cache/fabric initialization, flush/invalidate, VM fault/debug, and performance-monitoring code outside this chunk.

## Risks And Invariants

- Generated-register fidelity is the main invariant. A wrong literal can still compile but make the driver program or interpret the wrong hardware bit.
- Shift/mask pairs must remain synchronized. This chunk is balanced at 1,042 shifts and 1,042 masks, but local completeness checks still need to account for the starting boundary inside `PA_SC_SCREEN_EXTENT_MIN_1`.
- Many fields are status or completion bits adjacent to request/control bits, such as cache invalidate/complete, doorbell enable/hit, busy/stall status, and interrupt pending/status fields. Consumer code must distinguish read-only, write-one-to-clear, self-clearing, and writable fields from documentation or established helpers.
- Reserved or `UNUSED` masks are not software-owned scratch space. Their presence preserves generated bit coverage and should not encourage writes without hardware guidance.
- Low/high register pairs represent wider values split across 32-bit registers. Examples include occlusion counts, primitive counters, program counters, addresses, timer/cycle counters, GP register pairs, and performance counters; consumers need correct ordering and coherency handling when reading or writing paired values.
- Repeated MES/MEC/GFX aperture and GP-register layouts are easy to confuse. Instance prefixes and suffixes such as `CP_MES_`, `CP_MEC_`, `CP_GFX_RS64_*0`, and `CP_GFX_RS64_*1` are part of the hardware identity.
- Cache and fabric controls can have global performance or correctness effects. Misprogramming GL1/CH/GL2 clock-gating, writeback, NACK, address-match, invalidation, or throttle fields can cause hangs, stale data, bad debug results, or misleading performance counters.
- Many masks use the high bit (`0x80000000L`) or full width (`0xFFFFFFFFL`). Consumers must use unsigned-safe register types and avoid sign-sensitive arithmetic on these literals.

## Unresolved Cross-Chunk References

- The `PA_SC_SCREEN_EXTENT_MIN_1` comment header is immediately before line 27329, so the first register group is missing its local comment within this chunk.
- The address-block context for the initial PA/SQ/SQC/TA/DB/GDS/SPI definitions is before line 27329; this chunk first shows an explicit address-block marker at `gc_cprs64dec` on line 27794.
- `GE2_DIST_PERFCOUNTER2_LO` and following GE2 distribution performance counters continue after line 30062, so the visible `gc_perfddec` block is incomplete.
- The matching register offset macros and base-index definitions are outside this chunk in the GC 11.0.0 offset headers.
- Consumer code is needed to resolve which fields are read-only, write-only, write-one-to-clear, self-clearing, firmware-owned, or safe for direct driver writes.
- Hardware documentation or generated register metadata outside this file is needed for reset values, enum meanings, ordering constraints, aperture semantics, cache-invalidation completion rules, performance-counter selection/programming, and legal values for fields named `CHICKEN_BITS`, `RESERVED`, or `UNUSED`.
