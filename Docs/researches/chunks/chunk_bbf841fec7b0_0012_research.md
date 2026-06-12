# Chunk Research: chunk_bbf841fec7b0_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 27061-29650

## Scope

This chunk is a generated AMD GC 11.0.3 register bitfield mask/shift header segment. It contributes preprocessor macro APIs for register field packing and extraction, not executable functions. Consumers combine `*_SHIFT` and `*_MASK` definitions with register addresses from companion headers to program or decode GPU command processor, shader processor, cache, translation, power, throttling, and performance counter registers.

The first visible line, `SQ_SHADER_TMA_HI__ADDR_HI_MASK`, is the tail of a register definition that began before this chunk. The last visible register, `CP_ME_COHER_CNTL`, is incomplete at line 29650 and continues in the next chunk.

## API Surface

The public API in this chunk is a large set of `#define` constants named as:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major address blocks and register groups:

- `gc_pfonly_cpdec` at lines 27064-27173: `CP_DEBUG_2`, `CP_FETCHER_SOURCE`, and the `CP_DFY_*` diagnostic/fabric transaction interface. `CP_DFY_CNTL`, `CP_DFY_STAT`, `CP_DFY_ADDR_{HI,LO}`, `CP_DFY_DATA_0` through `CP_DFY_DATA_15`, and `CP_DFY_CMD` expose policy, memory type, write disable, LFSR reset, mode, enable, busy, burst count, target address, data payload, and command size fields.
- `gc_pfonly_cpphqddec` at lines 27176-27213: HPD/MES queue read-out queue offsets and `CP_HPD_STATUS0` queue state fields such as mapped queue, queue availability, MQD fetch, pending transfers, forced/frozen queue state, offload check, and force queue.
- `gc_pfonly_didtdec` at lines 27216-27302: DIDT indirect index/data and EDC controls, throttle controls, thresholds, stall patterns, status, overflow, and rolling power delta registers.
- `gc_pfonly_spidec` at lines 27305-27488: SPI debug controls for graphics/HP3D/compute pipes, wave stall controls, trap enable bits, reset debug disables, arbiter weights, feature controls, shader resource limits, and per-pipe/per-queue compute wavefront context save busy status.
- `gc_pfonly_tcpdec` at lines 27491-27600: TCP invalidate/status/control/credit macros. These cover busy status bits, forced hit/miss, DCC and cache behavior, ordering, ASTC tolerance, clock/power gating controls, request/miss gating, and FIFO/credit sizing.
- `gc_pfonly_gdsdec` at lines 27603-27623: GDS enhancement and OA CGPG restore fields, including memory violation reporting, interface clock gating override, VMID/MEID/PIPEID/QUEUEID, and reserved bits.
- `gc_pfonly_utcl1dec` at lines 27626-27707: UTCL1 control, invalidation request disabling, FIFO sizing, GCRD target disable, and credit-safe fields. These macros affect translation request/invalidations, duplicate/request squashing, range invalidation, fault lock control, repeaters, and target credits.
- `gc_pfonly_pmmdec` at lines 27710-27837: GCR and PMM controls. Fields include GCR work queue reductions, invalidation behavior, priority, target disabling/inactive status for SE and GL2A targets, TLB shootdown status/error, credits, and PMM interrupt/flush controls.
- `gc_pfonly_gccacdec` at lines 27840-28675: GC/SE CAC, EDC, throttle, power-break, PCC, DIDT stall pattern, hysteresis, performance counter, clock monitor, and indirect index/data definitions. This is the largest block in the chunk and includes many GC and SE CAC weight tables for IP blocks such as CP, EA, UTCL2, GDS, GE, PMM, GL2C, PH, SDMA, CHC, GUS, RLC, GRBM, TA, TD, TCP, SQ, SP, LDS, SQC, CU, BCI, CB, DB, RMI, SX, UTCL1, GL1C, SPI, PC, PA, and SC.
- `gc_pfonly2_spidec` at lines 28678-28966: `SPI_RESOURCE_RESERVE_CU_0` through `SPI_RESOURCE_RESERVE_CU_15` and corresponding `SPI_RESOURCE_RESERVE_EN_CU_0` through `SPI_RESOURCE_RESERVE_EN_CU_15`. Each CU reserve register exposes VGPR, SGPR, LDS, waves, and barrier resource fields; each enable register exposes enable, type mask, and queue mask fields.
- `gc_gfxudec` at lines 28969-29650: user/gfx CP registers for EOP completion addresses/data/fences, pipeline statistics counters, scratch registers and atomic scratch operations, append/fence state, PFP/ME atomic pre-op values, ME memory read/write control, semaphore wait/signal addresses, CP DMA PFP/ME controls/addresses/commands, DMA status/control/read tags, PFP IB/load control, ring/IB offsets, command buffer bases/sizes, EOP event/data controls, doorbell buffers, PFP completion status, predicate visibility, metadata/indirect/index/GDS backup addresses, sample status, and the beginning of `CP_ME_COHER_CNTL`.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. The effective flow is compile-time and call-site driven:

- Driver code selects a register field macro pair, shifts a field value by `*_SHIFT`, masks it with `*_MASK`, and ORs it into a 32-bit register value.
- Read paths use `*_MASK` and `*_SHIFT` to decode status fields such as busy bits, queue state, overflow counters, throttle level, context-save busy bits, pipeline counters, sample activity, and DMA state.
- Address programming is split into low and high fields. Many low address registers mask off alignment bits with `0xFFFFFFFC` or `0xFFFFFFF8`; high address fields are usually `0x0000FFFF`.
- Repeated low/high counter pairs define 64-bit values using two full-width 32-bit fields, for example VGT/PA/SC/GE/MS primitive and invocation counters.
- Repeated CU resource and CAC weight definitions form indexed tables encoded as separate macro names rather than arrays.

## State Represented

The macros describe hardware-visible state rather than C variables. Significant state categories include:

- Command processor debug and diagnostic state: CP debug disables, fetch source, DFY address/data/command/status, HPD queue state, append/fence data, scratch registers, atomic pre-op values, PFP/ME DMA controls, and PFP load/IB state.
- Queue and scheduling state: HPD queue mapping/availability, compute wavefront context-save busy bits across pipes and queues, SPI per-CU resource reservations, and resource reservation enable/type/queue masks.
- Cache and memory translation state: TCP status/control/credits, UTCL1 request/invalidation/fault controls, GCR target/command/status, CP DMA source/destination/cache/VMID/TMZ fields, semaphore addresses, metadata and indirect draw/dispatch addresses.
- Power and throttling state: DIDT EDC, GC EDC, PCC, PWRBRK, throttle control/status, stall patterns, hysteresis, rolling power delta, overflow counters, clock monitor, and performance counters.
- Performance/accounting state: CAC aggregate counters, CAC weight tables, pipeline statistics addresses, VGT/PA/SC/GE primitive and invocation counters, EDC/PCC/PWRBRK performance counters, and sample activity bits.

## Dependencies

This header segment depends on consumers knowing the corresponding register addresses and access rules, typically from nearby generated AMD register offset headers for the same ASIC family. The macros themselves do not include type safety, register access helpers, endianness conversion, or read/write sequencing.

Likely dependency patterns:

- AMDGPU register access code will include this header with generated offset headers such as GC 11.0.3 register address definitions.
- Register construction helpers depend on the invariant that every `*_SHIFT` matches its paired `*_MASK`.
- The repeated CP/PFP/ME naming assumes hardware engine distinctions understood by CP packet handling and ring management code.
- The CAC/EDC/DIDT/PWRBRK/PCC fields depend on firmware/SMU or power-management code knowing legal values and ordering constraints.

## Risks and Gotchas

- Boundary truncation: `SQ_SHADER_TMA_HI__ADDR_HI_MASK` has no visible paired shift/register comment in this chunk, and `CP_ME_COHER_CNTL` has only shifts visible here. Consumers need adjacent chunks for complete analysis.
- Generated macro API has no validation. Incorrect field values can silently spill unless callers mask values before shifting or use helper macros that do so.
- Several fields control debug disables, reset disables, clock gating, throttling, memory ordering, privilege, VMID, TMZ, cache policy, and semaphore/DMA behavior. Misprogramming these fields can cause hangs, data corruption, missed interrupts, incorrect memory visibility, or weakened isolation.
- Reserved fields appear in several registers (`reserved27`, `reserved31`, `RESERVED`, `UNUSED`, `RSVD`). Writing nonzero reserved bits can be hardware-sensitive.
- Spelling quirks are part of the ABI-like macro surface, such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE_*` and `SRC_VOLATLE`/`DST_VOLATLE`. Callers must use the generated names exactly.
- Many tables are manually expanded by macro name rather than represented structurally. This raises maintenance risk for off-by-one CU/queue/signal mapping assumptions in code that generates or references these names.
- Some status/counter registers use full 32-bit masks while high halves use only 16-bit address fields in address registers. Treating all `_HI` registers as full-width would be incorrect.

## Unresolved Cross-Chunk References

- Previous chunk: the complete `SQ_SHADER_TMA_HI` definition that owns line 27061.
- Previous or earlier chunks: companion register offset/address definitions for all registers named here.
- Next chunk: remaining `CP_ME_COHER_CNTL` mask definitions and any subsequent CP coherency controls.
- Cross-file: call sites that use these macros to program CP DMA, EOP events, GCR/UTCL1 invalidations, CAC/EDC throttling, and SPI resource reservation are needed to determine legal values, sequencing, and reset defaults.
