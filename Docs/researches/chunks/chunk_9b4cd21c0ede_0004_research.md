# Chunk Research: chunk_9b4cd21c0ede_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 7585-10048

## Scope

This chunk is a generated-style slice of the AMD GC 12.0.0 shift/mask header. It defines preprocessor constants for register bitfield positions and masks. There are no functions, structs, enums, storage objects, executable statements, or preprocessor conditionals in this range.

The visible range contains 2,148 `#define` lines. The exported API pattern is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a 32-bit register value.
- `<REGISTER>__<FIELD>_MASK`: bit mask for extracting or composing that field.

The chunk begins in the middle of `COMPUTE_REQ_CTRL` and ends after `GCVM_INVALIDATE_ENG3_SEM`; both boundary conditions mean the line range is not a self-contained register-block unit.

## APIs And Data Defined

Major register and field families in this range:

- Compute dispatch and shader programming fields: tail fields for `COMPUTE_REQ_CTRL`, static CU enable masks for `COMPUTE_STATIC_THREAD_MGMT_SE4` through `SE8`, user accumulator contribution fields, `COMPUTE_PGM_RSRC3` fields such as shared VGPR count, instruction prefetch size, `GLG_EN`, and `IMAGE_OP`, dispatch interleave sizing, relaunch payload/event/state fields, wave restore address fields, prescaled dispatch dimensions, `COMPUTE_USER_DATA_0` through `COMPUTE_USER_DATA_15`, dispatch tunnel/end data, and reserved SH data registers.
- RAS and CAC/EDC/throttle fields in `gc_gfx_cpwd_cpwd_rasdec` and `gc_gfx_cpwd_cpwd_pfonly_gccacdec`: `RAS_GE_SIGNATURE0`, CAC control windows/enables/snapshot selection, GC and per-SE aggregate counters, EDC enable/reset/threshold/stretch controls, throttle controls for EDC/PCC/PWRBRK/DIDT, stall pattern tables, hysteresis status, rolling power delta counters, clock monitor control, CAC soft snapshot, and many per-block CAC weight registers.
- GC EA CPWD and SE SDP fields: virtual-channel mapping, arbitration burst limits, priorities, tag and response-credit limits, per-VC reserve pools, request pass/block controls, link-manager timing/status controls, error status and clear bits, read/write backdoor command/data credit fields, SDP original-clock control, and SDP enable/early-credit fields. The CPWD and SE blocks use nearly parallel field layouts.
- GCR and PMM fields: `GCR_PIO_CNTL`/`GCR_PIO_DATA` register index/data and indirect access controls, plus PMM control/status fields for clock gating, reset, shadowing, power-down, clear, busy, timeout, halt/interrupt, and counter state.
- GCUTCL2 shared VM aperture and memory-location fields: NB MMIO base/limit, PCI control/arbitration, DRAM top, FB offset, system aperture default addresses, steering, shared virtual reset request/ack, cacheable DRAM and local sysmem address ranges, APT controls, local FB range and lock control, UTCL2 clock-gating controls, active function ID, busy control, harvest bypass groups, and group return fault status.
- GCVM L2 fields: L2 cache enable and cache-mode controls, invalidate controls, cache status and parity status, dummy page fault controls/address, protection fault controls/status/address/default-address fields, context-1 identity aperture and physical-offset fields, L2 control extensions, 16 MM group RT class fields in `GCVM_L2_MM_GROUP_RT_CLASSES`, bank-select reserved client IDs, cache parity injection/check controls, clock gating, GCR controls, walker macro/micro throttling, PTE cache dump controls, GPUVA/VMID translation-assist request/response address and attribute fields, bank-select masks, and credit-safety update fields.
- GCVM shared VC and context controls: FB location, AGP top/bottom/base, system aperture low/high addresses, L1 TLB controls, `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, `GCVM_CONTEXTS_DISABLE`, and invalidate engine semaphore fields for engines 0-3.

## Control Flow

There is no runtime control flow. The file section is a flat list of macro definitions grouped by generated `// addressBlock:` and `//<REGISTER>` comments.

Consumer control flow lives outside this chunk. Driver code will include this header, combine these masks and shifts with register offsets from the matching GC 12.0.0 offset header, and then use AMDGPU register access helpers to read, modify, write, poll, or decode hardware registers.

The ordering in this range is register-database order:

1. Finish a compute request-control/register-programming block.
2. Define RAS signature and GC CAC/EDC/throttle/power-management bitfields.
3. Define EA CPWD and EA SE SDP credit/arbitration/request-control bitfields.
4. Define GCR/PMM fields.
5. Define shared GCVM aperture, GCVM L2, shared VC, and per-VMID context-control fields.
6. Start the invalidate semaphore set, ending at engine 3.

## State And Data Effects

This header has no direct state effects. It does not allocate memory, mutate driver state, issue MMIO, synchronize, sleep, or take locks.

The constants are state-affecting only when used by consumers to compose register values. The affected hardware state includes:

- Compute scheduling/request policy, CU enable masks, dispatch interleaving, relaunch state, wave restore addresses, and user data payload registers.
- Power, energy, and throttling behavior through CAC, EDC, PCC, PWRBRK, and DIDT fields, including threshold programming, stall pattern generation, hysteresis, performance counters, and soft snapshots.
- EA/SDP transport behavior through VC mapping, credit reservation, burst limits, priority selection, pass/write/atomic request controls, blocking controls, and error handling.
- VM address translation behavior through GCMC aperture registers, L1 TLB enable/mode settings, GCVM L2 cache controls, invalidation controls, page fault policy, dummy/default page handling, cache parity behavior, and per-context page-table/fault settings.
- Fault reporting and diagnostics through GCVM protection fault status/address registers, translation-assist request/response registers, PTE cache dumps, CAC/EDC counters, PMM status, and GCR PIO data.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h` provides the corresponding register offset macros. This chunk supplies bit layout only, not addresses.
- AMDGPU GC, VM, GFX, compute, RAS, power-management, and debugging code consume these macros through register helper patterns such as read-modify-write, field extraction, and field update helpers.
- SOC15/IP version dispatch code decides whether GC 12.0.0 register layouts are valid for the active ASIC. This header itself has no runtime guard.
- Hardware register database generation is an external dependency. The local source shows the generated masks and shifts, but not the underlying silicon documentation or access restrictions.
- Multiword registers in this chunk depend on consumers pairing low/high halves correctly, such as wave restore addresses, GC CAC aggregate lower/upper counters, EDC thresholds, rolling power deltas, VM aperture addresses, protection fault addresses, identity aperture addresses, and translation-assist addresses.
- Repeated register instances depend on consumer code selecting the intended instance: compute static thread management SE4-SE8, per-SE CAC aggregate counters, VM contexts 0-15, and invalidate engines.

## Risks And Invariants

- Boundary risk: the chunk starts with `COMPUTE_REQ_CTRL__GLOBAL_SCANNING_EN__SHIFT`, while earlier fields for the same `COMPUTE_REQ_CTRL` register are before line 7585. A per-chunk analysis cannot treat the visible `COMPUTE_REQ_CTRL` list as complete.
- Boundary risk: the chunk ends at `GCVM_INVALIDATE_ENG3_SEM`. Later invalidate engine semaphore registers, if present, are outside this chunk.
- Every field should have a consistent `__SHIFT` and `_MASK` pair. Broken pairings can produce values that compile but read or write the wrong bits.
- Many fields use bit 31 masks such as `0x80000000L`. Consumers must avoid signed-int assumptions and should use the unsigned register-value types already expected by AMDGPU helpers.
- Fields named with `MASK_MASK`, such as throttle-source masks and link-manager mask fields, are generated names, not typographical errors. Renaming them manually would break existing include users.
- The GCVM context-control blocks for contexts 0-15 are intentionally repetitive. A single wrong field in one context can create a VMID-specific fault policy bug that is hard to detect by visual inspection.
- The power/throttle blocks expose enable, reset, override, force-stall, threshold, and pattern fields. Incorrect composition can cause severe performance loss, unexpected throttling, or failure to throttle when required.
- Fault-control fields include clear bits, retry/no-retry policy bits, interrupt enables, and crash-on-fault controls. Wrong use can lose fault diagnostics, generate interrupt storms, or convert recoverable faults into fatal events.
- Address split fields often mask only high nibble or low 32-bit portions. Consumers must shift and mask addresses exactly as required by the hardware register definition.
- This header supplies bit layout but not access semantics. Some fields are likely status-only, write-one-to-clear, latch-on-read, or require ordered programming, but that cannot be proven from this chunk alone.

## Unresolved Cross-Chunk References

- The `COMPUTE_REQ_CTRL` register definition starts before line 7585; only the tail shifts and masks are visible here.
- Earlier chunks contain the file-level license, include guard, and preceding GC 12.0.0 register field families.
- Later chunks contain any `GCVM_INVALIDATE_ENG4_SEM` and higher semaphore definitions, additional GCVM registers after engine 3, later address blocks, and the final include-guard `#endif`.
- Register offsets and base-index data are not in this file; they must be resolved through the matching GC 12.0.0 offset header.
- Actual consumers, sequencing rules, lock ordering, polling loops, reset ordering, and ASIC-specific applicability live in AMDGPU driver code and hardware documentation outside this macro-only chunk.
