# Chunk Research: chunk_586f4cf79eba_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`  
Line range: 5179-7651

## Scope

This chunk is a generated AMD GC 10.3.0 register shift/mask header slice. It contains C preprocessor constants only: `#define` macros for bit-field shifts and masks, with register-comment separators and address-block comments. There are no functions, structs, enums, includes, runtime branches, locks, allocations, or mutable software state in this range.

The range starts inside `SDMA1_RLC5_RB_CNTL`, after the first shifts for that register were defined in the previous chunk. It then completes most of the `SDMA1_RLC5` register group, covers the full repeated `SDMA1_RLC6` and `SDMA1_RLC7` RLC ring/IB/context groups, transitions into `gc_grbmdec`, covers a large `gc_cpdec` command-processor diagnostics/control block, and ends in `gc_padec` during `PA_SC_BINNER_EVENT_CNTL_3`. The final register is cut off before its last three masks.

Within lines 5179-7651, the slice contains 2,161 `#define` directives: 1,079 `__SHIFT` macros and 1,082 `_MASK` macros.

## APIs And Data Defined

The API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the field.
- Consumers pair these symbols with matching register offsets from `gc_10_3_0_offset.h`, typically through AMDGPU register helper macros and read/modify/write sequences.

Major groups visible in this chunk:

- `SDMA1_RLC5_*`, `SDMA1_RLC6_*`, and `SDMA1_RLC7_*`: ring buffer control/base/read pointer/write pointer, write-pointer polling, read-pointer writeback address, indirect-buffer control/base/offset/size, skip count, context status, doorbell state/log/offset, watermark, CSA address, IB sub-remaining size, preemption, dummy register, AQL control, minor pointer update, and `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL`.
- `GRBM_*` under `gc_grbmdec`: read timeout and read-error reporting, skew control, global and per-shader-engine busy/clean status, soft reset bits, graphics clock enable and idle wait controls, read/write error attribution, interrupt control, trap registers, DSM bypass, chip revision, queue targeting via `GRBM_GFX_CNTL`, IH credit, power halt controls, UTCL2 invalidation ranges, fence ranges, scratch registers, and async VF violation data.
- `CP_*` under `gc_cpdec`: CPC/CPF status, busy, and stalled-state diagnostics; command processor busy/stat summaries; MEC/ME control and halt/step/reset/instruction-cache invalidation fields; context status; ROQ/STQ/MEQ/CEQ thresholds, availability, and read/write pointer status; command-index/data access; header/instruction-pointer dumps; GRBM free counts; scratch index/data; privilege violation address and debug interrupt assertion bits.
- `VGT_*`, `IA_*`, `WD_*`, `GE_*`, `CC_GC_*`, `GC_USER_*`, and `GFX_PIPE_CONTROL` under `gc_padec`: cache invalidation behavior, ring sizes, tessellation/offchip parameters, transform-feedback base, FIFO depths, vertex reuse, latency controls, UTCL1 status/control, work distributor busy/QoS/configuration, shader-array disable/configuration, graphics pipeline control, primitive type/control, DMA LS/HS config, streamout delay, and WD buffer resources.
- `PA_*` tail of `gc_padec`: clipper/screen/raster-related status and enhancement fields, scan converter FIFO depth, trap-screen non-privileged write locks, forced end-of-vector counters, and binner event control maps for event-to-binning behavior.

## Control Flow

There is no runtime control flow in this chunk. The operational pattern is compile-time macro expansion:

1. Driver code includes `gc_10_3_0_offset.h` and `gc_10_3_0_sh_mask.h`.
2. Code selects an `mm*` register offset and uses `__SHIFT`/`_MASK` constants to build or decode a 32-bit register value.
3. Runtime AMDGPU helpers issue MMIO reads/writes or indexed register accesses outside this header.

The control semantics implied by field names, such as halting ME/MEC engines, resetting pipes, invalidating caches, polling write pointers, acknowledging doorbells, or triggering binner event behavior, are not implemented here. This header only defines bit positions.

## State And Data Effects

This file slice has no direct state effects: it does not read memory, write memory, perform MMIO, allocate objects, or define variables. It describes hardware state that other code may manipulate.

Important hardware-state categories modeled here:

- SDMA RLC queue state: ring enable/size/VMID/privilege, base addresses, read/write pointers, writeback and polling addresses, indirect-buffer control, doorbell capture/logging, context idle/expired/exception/preempted status, AQL packet sizing, mid-command saved data, and preemption control.
- GRBM global graphics state: overall and per-SE busy/clean flags, request-pending flags from SDMA/RLC/CP/TA/TCP/SPI/SC/PA/DB/CB paths, soft-reset targets, clock/power controls, read/write error source attribution, trap data, scratch registers, and virtualization violation fields.
- CP command pipeline state: MEC/CPC/CPF busy and stall attribution, queue availability/thresholds, ROQ/STQ/MEQ/CEQ pointer status, ME/MEC halt/step/reset controls, instruction-cache invalidation, context counts, command-index/data windows, and privilege/debug interrupt reporting.
- PA/VGT/WD/GE geometry and raster state: cache invalidation policy, tessellation/offchip buffer settings, draw/primitive DMA control, FIFO depths, UTCL1 fault/retry/PRT state, shader-array disable/configuration, work-distributor busy flags, and PA clipper/binner/scanner event controls.

Most fields are 32-bit register subfields. Some are single-bit flags, while others are multi-bit counters, selectors, sizes, IDs, thresholds, addresses, or packed event-control values. The header does not encode reset values, legal enumerations, read/write permissions, write-one-to-clear behavior, timing constraints, or reserved-bit preservation rules.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; examples include `mmSDMA1_RLC5_RB_CNTL` at `0x08e8`, `mmSDMA1_RLC6_RB_CNTL` at `0x0940`, `mmSDMA1_RLC7_RB_CNTL` at `0x0998`, `mmGRBM_STATUS2` at `0x0da2`, `mmCP_CPC_STATUS` at `0x0e24`, `mmVGT_CACHE_INVALIDATION` at `0x0fc0`, and `mmPA_SC_BINNER_EVENT_CNTL_0` at `0x106c`.
- Reset/default values, where available, are expected in the sibling `gc_10_3_0_default.h` header rather than this shift/mask header.
- Direct include sites found in this tree are `amdgpu_amdkfd_gfx_v10_3.c`, `amdgpu_sdma.c`, `gfxhub_v2_1.c`, `sdma_v5_2.c`, and `pm/swsmu/smu11/vangogh_ppt.c`.
- Runtime behavior depends on AMDGPU register access helpers and IP-specific code in SDMA, GFXHUB, AMDKFD, and SMU paths. This chunk does not show those callers' sequencing.
- Sibling generated headers for other GC/IP versions contain homologous names but are separate hardware contracts; masks should not be copied across versions without confirming the target offset/mask set.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can program the wrong queue, reset bit, cache-invalidation mode, busy/status bit, privilege-violation field, or binner event selector.
- Chunk boundaries are not register-aligned. `SDMA1_RLC5_RB_CNTL` begins before line 5179, and `PA_SC_BINNER_EVENT_CNTL_3` continues after line 7651.
- Prefixes carry hardware meaning. `SDMA1_RLC5`, `SDMA1_RLC6`, and `SDMA1_RLC7` are repeated queue contexts; `GRBM`, `CP_CPC`, `CP_CPF`, `VGT`, `WD`, `GE`, and `PA_SC` target different blocks and should not be normalized together.
- Reserved fields such as `RESERVED_0`, `RESERVED_9`, `RESERVED_35`, and `RESERVED_50` are still generated API tokens. Runtime code should normally preserve reserved bits unless an authoritative sequence states otherwise.
- Some generated names contain hardware spelling quirks, such as `SEMAPOHRE`. These are part of the public macro contract and should not be spelling-corrected casually.
- Several fields imply side effects by name, including `SOFT_RESET`, `HALT`, `STEP`, `INVALIDATE_ICACHE`, `IB_PREEMPT`, `CACHE_FLUSH`, `RESET_*`, and `*_INT_ENABLE`. The side effects occur only when downstream code writes the associated registers.
- Status and control registers are interleaved. Consumers must distinguish read-only status fields, writable control fields, sticky error fields, and self-clearing controls from external documentation or consuming code; the header provides no access metadata.
- Multiple fields represent addresses or aligned offsets with low bits omitted, for example SDMA/IB/CSA/poll addresses and GRBM trap/invalidation ranges. Callers must shift and align values according to the masks, not treat all `ADDR` or `OFFSET` fields as raw byte addresses.

## Unresolved Cross-Chunk References

- Previous chunk: the first `SDMA1_RLC5_RB_CNTL` fields are outside this range, including at least `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, and `RPTR_WRITEBACK_TIMER` shifts.
- Previous chunk: earlier `SDMA1_RLC0` through `SDMA1_RLC4` groups establish the repeated pattern that `SDMA1_RLC5` continues.
- Next chunk: `PA_SC_BINNER_EVENT_CNTL_3__ENABLE_NGG_PIPELINE_MASK`, `PA_SC_BINNER_EVENT_CNTL_3__ENABLE_LEGACY_PIPELINE_MASK`, and `PA_SC_BINNER_EVENT_CNTL_3__DRAW_DONE_MASK` are immediately after this range and are needed to complete the final register.
- Next chunk: later PA/SC binner timeout, performance, and enhancement registers continue the raster/binner control sequence.
- Offset definitions, reset/default values, valid enumerated values, read/write permissions, and the actual SDMA/GRBM/CP/PA programming sequences are outside this chunk.
