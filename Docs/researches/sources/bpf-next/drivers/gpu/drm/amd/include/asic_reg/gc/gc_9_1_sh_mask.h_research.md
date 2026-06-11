# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Chunk count: 13

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00001-of-00013_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00002-of-00013_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00003-of-00013_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00004-of-00013_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00005-of-00013_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00006-of-00013_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00007-of-00013_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00008-of-00013_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00009-of-00013_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00010-of-00013_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00011-of-00013_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00012-of-00013_research.md` |
| 13 | 3145728-3303247 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h/chunk-2ce2b0597539-00013-of-00013_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2ce2b0597539-00001-of-00013`

Partial file: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

**Purpose**  
This is a pure register bitfield-definition header for AMD GC 9.1 hardware. It exposes compile-time constants for bit `__SHIFT` and `__MASK` positions used to pack/unpack MMIO register values; there are no functions, types, or executable logic in the visible chunk.

**Important symbols / configuration**  
- Global pattern: every field is emitted as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Callers are expected to form values with the usual `((x << SHIFT) & MASK)` pattern.
- `gc_grbmdec` block covers graphics register-bus manager state/control:
  - Status and per-SE busy bits: `GRBM_STATUS`, `GRBM_STATUS2`, `GRBM_STATUS_SE0..SE3`.
  - Reset/power/clocking: `GRBM_SOFT_RESET`, `GRBM_PWR_CNTL`, `GRBM_PWR_CNTL2`, `GRBM_CGTT_CLK_CNTL`, `GRBM_GFX_CLKEN_CNTL`.
  - Error/diagnostic paths: `GRBM_READ_ERROR`, `GRBM_READ_ERROR2`, `GRBM_WRITE_ERROR`, `GRBM_IOV_ERROR`, `GRBM_RSMU_READ_ERROR`, scratch regs `GRBM_SCRATCH_REG0..7`.
  - Virtualization/addressing-related fields appear via `VFID`, `VF`, `VMID`, and UTCL2 invalidation range registers.
- `gc_cpdec` block covers command processor micro-engines and queues:
  - Busy/stall telemetry: `CP_CPC_STATUS`, `CP_CPF_STATUS`, `CP_BUSY_STAT`, `CP_STAT`, `CP_STALLED_STAT1..3`, `CP_CPC_BUSY_STAT`.
  - Engine control/reset: `CP_ME_CNTL`, `CP_MEC_CNTL`, instruction pointers/header dumps for `ME`, `PFP`, `CE`, `MEC1`, `MEC2`.
  - Queue/ring watermarks and occupancy: `CP_ROQ_THRESHOLDS`, `CP_QUEUE_THRESHOLDS`, `CP_MEQ_THRESHOLDS`, `CP_ROQ_AVAIL`, `CP_STQ_AVAIL`, `CP_MEQ_AVAIL`, `CP_RB*_RPTR`.
  - Context/PRT stats knobs: `CP_CNTX_STAT`, `CP_PRT_LOD_STATS_CNTL0..3`.
- `gc_padec` block covers input assembler / VGT / primitive assembly / raster front-end:
  - Pipeline/cache controls: `VGT_CACHE_INVALIDATION`, `VGT_DMA_CONTROL`, `VGT_DMA_PRIMITIVE_TYPE`, `VGT_SYS_CONFIG`.
  - Busy/status registers: `IA_CNTL_STATUS`, `VGT_CNTL_STATUS`, `WD_CNTL_STATUS`, `PA_SU_CNTL_STATUS`.
  - UTCL1 controls/status for `WD`, `IA`, `PA`: `WD_UTCL1_*`, `IA_UTCL1_*`, `PA_UTCL1_CNTL1/2`.
  - Binner/event programming is heavily represented: `PA_SC_BINNER_EVENT_CNTL_0..3`, `PA_SC_BINNER_PERF_CNTL_*`, `PA_SC_BINNER_TIMEOUT_COUNTER`.
  - Numerous tuning/quirk knobs live in `PA_CL_ENHANCE`, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_DSM_CNTL`.
- `gc_sqdec` block covers shader core / cache / LDS / trap memory:
  - Core config: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_RUNTIME_CONFIG`.
  - Scratch/trap/shared-memory programming: `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_SHADER_TBA/TMA_{LO,HI}`.
  - UTCL1 cache behavior: `SQ_UTCL1_CNTL1/2`, `SQ_UTCL1_STATUS`.
  - Reliability/test hooks: `SQ_DSM_CNTL*`, `SQC_DSM_CNTL*`, `SQC_EDC_FUE_CNTL`, `SQC_EDC_CNT2` (chunk ends inside this family).

**Dependencies**  
- Depends only on the C preprocessor in the visible file.  
- Operationally, these masks require companion register-offset definitions and caller-side bitfield helpers, but those are not shown in this chunk.  
- The address-block comments (`gc_grbmdec`, `gc_cpdec`, `gc_padec`, `gc_sqdec`) are the main visible organization mechanism.

**Integration role**  
This header is hardware-interface glue: it encodes the exact GC 9.1 register layout used by low-level GPU driver code. It is ABI/binary-tooling-relevant because incorrect masks/shifts directly change the bits written to device registers, affecting reset, queue control, VM behavior, cache invalidation, performance counters, and fault reporting.

**Risks**  
- Extremely high correctness sensitivity: one wrong mask/shift silently programs the wrong hardware bits.
- Heavy repetition makes copy/paste drift easy, especially across `SE0..SE3`, `ME1/ME2`, and similar UTCL/DSM families.
- Debug/error-injection registers (`*_DSM_*`, `*_EDC_*`) are risky if reused outside diagnostics.
- Virtualization fields (`VFID`, `VF`, `VMID`) and invalidate controls are particularly safety-critical.
- This chunk is partial and ends mid-definition (`SQC_EDC_CNT2`), so conclusions should be limited to the visible families only.

**Study notes**  
- Read it as a generated hardware map, not handwritten logic.
- Best approach is by block: `GRBM` for top-level GPU state, `CP` for command submission, `PA/VGT/WD/IA` for front-end pipeline, `SQ/SQC/LDS` for shader/cache internals.
- When tracing a register, pair the `__SHIFT` and `_MASK` symbols immediately; they are the canonical field contract.
- Status/control/error families repeat a consistent naming scheme, which makes grep-based reverse lookup effective.

### Chunk 2: `chunk-2ce2b0597539-00002-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.1 shader/graphics blocks. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic here; the file’s role is to let driver code pack, unpack, test, and compose 32-bit hardware register values safely.

Important symbol groups visible here include:

- SQ/SQC fields: shader queue commands, indirect indexing/data, instruction encodings, EDC counters, thread trace token formats, buffer/image/sampler resource descriptors, scratch descriptors, UTCL1 cache controls/status.
- SPI/SX fields: shader processor input/debug controls, CU enable masks, wave lifetime counters/status, load-balancer counters, trap-screen base/minimum GPR fields.
- TD/TA fields: texture data/address control, status, DSM/error-injection controls, scratch registers, texture filtering/determinism/cache behavior knobs.
- GDS fields: global data share config/status, protection fault reporting, EDC counters, DSM/error injection, watchdog counters.
- DB/RB/GB fields: depth buffer debug/control, cache/fifo/watermark settings, DFSM controls, backend redundancy/disable, and `GB_ADDR_CONFIG` GPU memory layout fields.

Dependencies are implicit: consumers must know the corresponding register addresses from nearby AMD ASIC register headers and must use these masks with the correct GC 9.1 hardware generation. The constants are ABI/binary-tooling relevant because they describe exact on-wire/on-register bit layouts for GPU command, trace, descriptor, cache, fault, and performance data.

Integration role: this header likely supports AMDGPU low-level register programming, diagnostics, error reporting, shader instruction/resource descriptor decoding, and performance/thread trace tooling. Code using it will typically combine masks with shifts, e.g. `(value & FIELD_MASK) >> FIELD_SHIFT`, or set fields by shifting into the masked position.

Risks and cautions:

- Many fields are hardware-control or debug/error-injection related; incorrect values can affect GPU stability, cache behavior, fault handling, or performance counters.
- Several names are repeated across logical blocks, such as `SQ_EDC_CNT`, so consumers must include/use the intended register context.
- The chunk begins and ends mid-file, so include guards, address definitions, nearby enum values, and trailing definitions are not visible.
- Masks use `L` suffix constants and assume 32-bit register semantics; care is needed with signedness and wider integer promotion in C expressions.
- Reserved/unused masks are present and should generally be preserved unless hardware documentation says otherwise.

Study notes: this file is best read as a machine-readable map of hardware bit layouts, not as hand-authored driver logic. The most useful learning path is to pair each `*_MASK`/`*_SHIFT` group with the matching register address header and then inspect call sites that read or write those registers.

### Chunk 3: `chunk-2ce2b0597539-00003-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is a hardware register bitfield header for AMD GC 9.1 GPU blocks. It defines C preprocessor constants for field shifts and masks, using the convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, types, control flow, or includes visible here; its purpose is to let driver code compose, extract, and update MMIO register values without hard-coded bit positions.

Important visible register groups include:

- `CC_RB_DAISY_CHAIN`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE`: render-backend routing, redundancy, harvesting/disable masks.
- `GB_ADDR_CONFIG_READ`, `GB_TILE_MODE0` through `GB_TILE_MODE31`, and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15`: graphics backend address/tile/macro-tile layout fields such as pipe count, bank interleave, shader engines, array mode, pipe config, tile split, sample split, bank width/height, and macro tile aspect.
- `CB_HW_CONTROL*`, `CB_HW_MEM_ARBITER_*`, and `CB_DCC_CONFIG`: color buffer/cache controls, arbitration weights, FIFO/cache depths, DCC overwrite combiner, and many optimization-disable or workaround bits.
- `GCEA_*`: graphics client external access / error-detection and credit-control fields, including EDC counters, DSM/error injection controls, TCC/XBR credits, probe mapping, SDP credits, and status bits.
- `RMI_*`: RMI control/status, xbar config, UTCL1 controls, scoreboard flush/invalidation state, formatter controls, clock control, spare bits, and busy/error status.
- `port_[a-d]_*`: debug port address/data register fields with `Index`, `ReadEnable`, and 32-bit data halves.
- `ATC_L2_*`: ATC L2 translation/cache controls, cache data registers, invalidation behavior, parity/status, clock gating, and memory power timing.
- `VM_L2_*`: GPU virtual memory L2 cache controls, invalidation, protection fault control/status/address registers, identity aperture/physical offset, MM real-time class grouping, cache parity, and clock gating.
- `VM_CONTEXT0_CNTL` through the start of `VM_CONTEXT9_CNTL`: repeated per-context VM enable/page-table/protection-fault interrupt/default policy fields.

Dependencies are purely textual: downstream AMDGPU code can include this header and pair these masks with register address definitions from companion GC 9.1 headers. The constants encode a hardware ABI: changing a value changes how the driver programs or decodes GPU registers.

Risks and gotchas:

- The file is highly mechanical and repetitive; copy/paste or generator errors would be hard to spot manually.
- Many masks occupy high bits such as `0x80000000L`; users should avoid signed-int assumptions and prefer unsigned register storage.
- Some field names already contain `MASK`, producing symbols like `DISABLE_FULL_WRITE_MASK_MASK`; consumers must use exact names.
- Error injection, fault, cache invalidation, and clock-gating fields are sensitive; incorrect writes could cause hangs, false faults, or broken VM behavior.
- This is a partial chunk: it starts mid-file after `GPU_ID__GPU_ID_MASK` and ends truncated during `VM_CONTEXT9_`, so nearby context, include guards, register addresses, and remaining context registers are not visible.

Study notes: read each register as a 32-bit packed layout. Use `MASK` to isolate bits and `SHIFT` to normalize field values. Repeated families such as `GB_TILE_MODE<n>` and `VM_CONTEXT<n>_CNTL` share identical layouts, which suggests driver loops or indexed register programming elsewhere.

### Chunk 4: `chunk-2ce2b0597539-00004-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is a generated-style AMD GPU register field mask/shift header for GC 9.1 ASIC blocks. It contains only preprocessor constants, no executable logic. The visible portion describes bit positions and masks for VM contexts, VM invalidate engines, memory-controller VM aperture/registers, and GCEA DRAM/IO address decode and arbitration controls.

Important symbols are grouped by register comments:

- `VM_CONTEXT10_CNTL` through `VM_CONTEXT15_CNTL`: repeated VM context control fields such as `ENABLE_CONTEXT`, page table depth/block size, retry behavior, and interrupt/default enables for range, dummy page, PDE0, valid, read, write, and execute protection faults.
- `VM_CONTEXTS_DISABLE`: one disable bit per VM context 0-15.
- `VM_INVALIDATE_ENG*_SEM`, `REQ`, `ACK`, `ADDR_RANGE_LO32`, `ADDR_RANGE_HI32`: per-engine VM invalidation controls for engines 0-17. Request fields include per-VMID invalidation bitmap, flush type, L2/L1 PTE/PDE invalidation controls, and protection fault status clear. ACK mirrors per-VMID completion plus semaphore state.
- `VM_CONTEXT*_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, `END_ADDR_*`: per-context page-table base and logical address range fields for contexts 0-15.
- `MC_VM_*`, `MC_SHARED_VIRT_RESET_REQ`, `MC_MEM_POWER_LS`: memory-controller VM aperture, framebuffer, MMIO, DRAM top, steering, reset, cacheable/local HBM, and TLB-related bit definitions.
- `GCEA_*`: graphics client/external address fabric controls, including DRAM/IO client-to-group maps, group-to-VC maps, lazy/flush timers, CAM depth/reorder limits, page/group burst limits, priority age/queuing/fixed/urgency/quantum thresholds, address normalization, address decode, hashing, chip-select base/mask/config/selectors, and row/column/rank mapping fields.

Dependencies are implicit C preprocessor usage: downstream AMDGPU code can include this header and combine constants with register access helpers from elsewhere. The constants are ABI/binary-tooling relevant because they encode hardware-visible register layouts; a wrong shift or mask changes MMIO programming behavior.

Integration role: this file is a low-level hardware contract layer between the driver and GC 9.1 register programming code. Higher-level VM, TLB invalidation, memory aperture setup, and GCEA address decode logic likely uses these names to construct register values without hard-coded bit literals.

Risks: the file is highly repetitive and machine-generated, so manual edits are error-prone. Many register families differ only by numeric suffix; copy/paste mistakes would compile cleanly but program the wrong hardware field. The chunk begins and ends mid-file, with the final visible token truncated at `#d`, so no conclusions should be drawn about include guards, generation metadata, or subsequent definitions.

Study notes: read these constants as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK` pairs. For multi-bit fields, mask width and shift together define encoding; for single-bit controls, mask is usually `1 << shift`. The VM invalidate section is especially important for understanding GPU page table/TLB synchronization across VMIDs and invalidate engines.

### Chunk 5: `chunk-2ce2b0597539-00005-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

Partial view of a generated AMDGPU GC 9.1 register bitfield mask header. This chunk contains `#define` constants for register field shifts and masks, grouped by hardware address blocks such as `gc_tcdec`, `gc_shdec`, and `gc_cppdec`. It has no functions, types, or runtime logic; its role is ABI-adjacent hardware register programming support.

Important symbol families:

- `GCEA_*`: arbitration, priority, urgency, credits, virtual-channel reserve, latency sampling, and performance-counter fields. These describe bit layouts for IO/DRAM/GMI priority and SDP arbitration controls.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, `TCC_*`, `TCA_*`: texture/cache path control, status, invalidation, address hashing, cache policy, EDC counters, DSM/error-injection controls, writeback/invalidate, and burst controls.
- `SPI_SHADER_*`: graphics shader program/user-data registers for PS, VS, GS, ES, HS, LS, and common shader data. Includes resource register fields like `VGPRS`, `SGPRS`, `FLOAT_MODE`, `SCRATCH_EN`, `USER_SGPR`, `LDS_SIZE`, `EXCP_EN`, CU enable masks, SIMD disable masks, and shader program address low/high fields.
- `COMPUTE_*`: compute dispatch and shader execution state, including dispatch dimensions, starts/restarts, thread counts, program address, scratch base, program resources, VMID, CU/static thread management, temporary ring sizing, restore/relaunch, and user data.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor fields for DFY control/status/data, interrupt metadata, graphics error reporting, and UTCL1 controls.

Dependencies are implicit: consumers must include this header alongside matching register offset headers and use AMDGPU register write/read helpers elsewhere. The chunk itself depends only on the C preprocessor. The naming convention pairs every field with `__SHIFT` and `_MASK`, enabling call sites to construct register values by shifting field values and masking them.

Integration role: this file is a hardware contract between AMDGPU driver code and GC 9.1 ASIC registers. It lets driver code avoid magic numeric bit positions when programming shader stages, compute dispatch state, cache/TCC/TCP behavior, performance counters, arbitration policy, and command-processor status/error controls.

Risks and cautions:

- The chunk begins mid-token with `efine`, showing this is a partial slice; do not treat it as standalone compilable source.
- Constants are hardware-version-specific. Reusing these masks for another GC generation can silently corrupt register programming.
- Many fields use high-bit masks such as `0x80000000L`; consumers should use unsigned-width-aware operations to avoid signedness surprises on platforms where `long` handling matters.
- Repeated full-register `DATA_MASK 0xFFFFFFFFL` definitions are intentionally broad; callers must know register semantics, not just field width.
- Error-injection and reset/invalidate controls (`DSM`, `SOFT_RESET`, `INVALIDATE`, `BYPASS`, `FORCE_*`) are especially sensitive because a wrong bit can affect cache coherency, fault handling, or GPU hangs.

Study notes: read this as a map, not behavior. The main pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Useful clusters for compiler/GPU ABI study are `SPI_SHADER_PGM_RSRC*_*` and `COMPUTE_PGM_RSRC*`, because they encode shader resource requirements such as VGPR/SGPR counts, LDS size, scratch enablement, exception masks, and user SGPR layout.

### Chunk 6: `chunk-2ce2b0597539-00006-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the GC 9.1 graphics command processor and shader interfaces. It defines `#define` constants only: each register field has a `__SHIFT` and `MASK` macro used by driver code to pack, extract, or test hardware register values.

Important visible areas:

- Command processor ring setup: `CP_RB*_BASE`, `CP_RB*_CNTL`, `CP_RB*_WPTR`, `CP_RB*_RPTR_ADDR`, `CP_RB*_DOORBELL_CONTROL`, `CP_RB_VMID`, and active/status macros describe ring buffer base addresses, sizes, cache policy, VMID assignment, doorbell offsets, and read/write pointer reporting.
- Interrupt control/status: `CP_INT_CNTL`, `CP_INT_STATUS`, per-ring `CP_INT_CNTL_RING*`, `CP_INT_STATUS_RING*`, and ME/CPC pipe interrupt registers expose enable/status bits for GPF, ECC, privilege violations, opcode errors, timestamps, dequeue requests, and generic interrupts.
- Compute and graphics queue control: `CP_HQD_*`, `CP_MQD_*`, `CP_GFX_MQD_*`, and `CP_HPD_*` define hardware queue descriptor state, MQD base addresses, queue activation, PQ/IB/EOP queues, dequeue requests, context save, AQL control, and queue error reporting.
- Doorbell scheduling: `CP_RB_DOORBELL_CONTROL_SCH_0` through `_7`, `CP_RB_DOORBELL_CLEAR`, `CP_PQ_STATUS`, and `CP_RB_STATUS` define scheduler queue doorbell enable/hit/clear state.
- UTCL1 and memory fault state: `CPF_UTCL1_*`, `CPG_UTCL1_*`, `CPC_UTCL1_*`, and `CP_HPD_UTCL1_*` expose fault/retry/PRT detection, error address, VMID, and client IDs.
- SPI arbitration/resource controls: `SPI_ARB_*`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_RESOURCE_RESERVE_CU_*`, and `SPI_RESOURCE_RESERVE_EN_CU_*` describe shader processor arbitration and per-CU resource reservation for VGPR, SGPR, LDS, waves, barriers, queue masks, and enable bits.
- Power/reliability controls: `CP_PWR_CNTL`, `CP_MEM_SLP_CNTL`, `CP_ECC_FIRSTOCCURRENCE`, `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`, `GC_CAC_*`, `GC_DIDT_*`, and `GC_EDC_CTRL` cover clock halt, memory sleep, ECC/EDC, CAC aggregation, and DIDT throttling configuration.
- Address block comments visible here include `gc_cppdec2`, `gc_spipdec`, `gc_cpphqddec`, `gc_didtdec`, and `gc_gccacdec`, grouping register definitions by hardware decoder/block.

Dependencies are purely preprocessor-level in this chunk. There are no includes, types, functions, or inline helpers visible. Consumers are expected to combine these masks and shifts with register addresses from elsewhere; this file itself supplies field layout, not register offsets.

Integration role: this header is ABI/binary-tooling-relevant because the constants encode the hardware register contract. Values such as `0xFFFFFFFCL`, `0xFFFFF000L`, and shifts like `0x2`, `0x3`, or `0xc` indicate alignment requirements for GPU-visible addresses. Incorrect masks would cause malformed MMIO/register programming rather than ordinary software failures.

Risks and cautions:

- Many macros are mechanically repetitive with subtle differences, especially ring `0/1/2`, ME `1/2`, pipe `0-3`, and CU `0-15` variants. Copying a neighboring macro can silently target the wrong queue or interrupt source.
- Some similar fields differ by name or width, e.g. `CP_INT_STATUS_RING0__GCNTX_BUSY_INT_STAT` versus other `CNTX_BUSY` names, and `CP_RB2_WPTR_MASK` is narrower than `CP_RB0/1_WPTR_MASK`.
- Reserved fields are still defined in places; driver code should avoid treating reserved masks as general-purpose writable bits unless hardware documentation requires it.
- `0x80000000L`-style masks depend on the consumer using appropriate unsigned register-width handling. Treat these as 32-bit hardware fields, not signed arithmetic values.
- This is likely generated register metadata; manual edits should be avoided unless regenerating or syncing from the authoritative hardware description.

Study notes: read each register as a packed 32-bit layout. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For address fields, the mask often encodes required alignment by clearing low bits. For queue programming, study `CP_HQD_PQ_CONTROL`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_HQD_IB_CONTROL`, `CP_HQD_EOP_CONTROL`, and `CP_MQD_CONTROL` together because they define the core queue execution, memory, and privilege/cache-policy state visible in this chunk.

### Chunk 7: `chunk-2ce2b0597539-00007-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is a hardware register bitfield header for AMD GC 9.1 GPU blocks. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic here; its purpose is to let driver code construct, extract, or update packed 32-bit MMIO/register values without hard-coding bit positions.

Important visible register groups include:

- Power/reliability controls: `GC_EDC_*`, `GC_DIDT_DROOP_CTRL`, `GC_EDC_DROOP_CTRL`, CAC indirect index/data registers.
- TCP/cache/VM controls: `TCP_WATCH[0-3]_*`, `TCP_GATCL1_CNTL`, `TCP_UTCL1_CNTL*`, `TCP_UTCL1_STATUS`, `TCP_PERFCOUNTER_FILTER*`.
- GDS resource partitioning and reset: `GDS_VMID[0-15]_BASE/SIZE`, `GDS_GWS_VMID[0-15]`, `GDS_OA_VMID[0-15]`, `GDS_GWS_RESET0/1`, `GDS_OA_RESET*`, context-switch counters.
- RAS signature capture: `RAS_SIGNATURE_CONTROL`, `RAS_SIGNATURE_MASK`, many `RAS_*_SIGNATURE*` full-width signature registers.
- Graphics pipeline state: depth/stencil DB registers, PA scissor/viewport/raster config registers, CB masks/blend constants, SPI pixel shader input controls.

Dependencies are implicit: consumers need the matching register-address header for actual register offsets, plus AMDGPU register access helpers/macros elsewhere. This file supplies only field metadata; it does not define register addresses, types, enums, or validation helpers.

Integration role is ABI/binary-tooling relevant because these constants encode the hardware programming interface. Driver command emission, context setup, debug tooling, RAS handling, perf counters, and register dumps may all depend on these masks matching the ASIC spec exactly.

Risks:

- Off-by-one shifts or wrong masks silently program hardware incorrectly.
- Many repeated indexed registers are mechanically similar; copy/paste or generation errors are plausible.
- Some fields cover full 32-bit words, while others are subfields; callers must mask and shift correctly.
- The chunk begins and ends mid-file, with the last visible line truncated at `SPI_PS_INPUT_CNTL_14__FP16_INTERP_MODE_MAS`, so completeness cannot be assessed from this view.
- Constants use `L` suffix; consumers should avoid type-width assumptions outside normal kernel integer contexts.

Study notes: read this as a generated register schema, not as handwritten control flow. The useful mental model is “register namespace plus bit layout.” For practical use, pair each `*_MASK` with its corresponding `*_SHIFT`, and look for repeated families like VMID, viewport, scissor, and SPI input controls when writing loops or table-driven code.

### Chunk 8: `chunk-2ce2b0597539-00008-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

Partial header chunk defining AMD GFX9.1 register bitfield shifts and masks. It contains only preprocessor constants, no executable code. The file is intended to pair with register address headers so driver code can pack, mask, and decode hardware register values without hardcoded bit arithmetic.

Important symbol groups visible here:

- `SPI_*`: shader processor interpolation and pixel/vertex shader input/export controls, including `SPI_PS_INPUT_CNTL_15` through `_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, shader export formats, barycentric controls, temporary ring sizing, and interpolation setup.
- `SX_*` and `CB_BLEND*`: shader export/blend and color buffer blend optimization controls for MRTs 0-7.
- `DB_*`: depth/stencil, EQAA, shader depth export, HTILE, preload, alpha-to-mask, and stencil result compare state.
- `PA_*`: primitive assembly/rasterization/clip/scissor/sample controls, including clip control, viewport transform, line/point state, MSAA sample locations, conservative rasterization, binning, and shader control.
- `VGT_*`: vertex geometry/tessellation/streamout/draw/index/event controls, including shader stage enablement, GS/ES ring sizing, DMA draw parameters, streamout buffer state, tessellation distribution, and primitive ID handling.
- `CB_COLOR0_*` and beginning of `CB_COLOR1_*`: color target base addresses, metadata addresses, view/attrib/info fields, DCC, CMASK/FMASK, and clear words.

Dependencies are implicit C preprocessor use by AMDGPU DRM code. The constants use a consistent generated naming convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, with masks expressed as `L` suffixed integer literals. Consumers likely combine these with register writes, read-modify-write helpers, or macros that shift field values into masked positions.

Integration role is ABI/binary-tooling relevant because these values encode hardware register layout. Any incorrect shift or mask changes command stream programming and can corrupt GPU state, rendering output, memory addressing, synchronization, or depth/color behavior. Repeated MRT and sample-location patterns suggest generated hardware-description output rather than hand-maintained logic.

Risks and cautions:

- The chunk begins and ends mid-file; visible content starts after a truncated prior define and ends at an incomplete `#define`, so this chunk alone is not syntactically complete.
- Many fields are repeated across indexed registers; copy/paste or generator errors would be hard to spot manually.
- Some names include double `MASK` forms such as `VGT_STRMOUT_CONFIG__RAST_STREAM_MASK_MASK`, which appear intentional because the field name itself includes `MASK`.
- Reserved fields are exposed in `VGT_GS_MODE`; writing reserved bits can be hardware-sensitive.
- Full-width masks like `0xFFFFFFFFL` and high-bit masks like `0x80000000L` should be used with unsigned-width care in consumers.

Study notes: treat this file as a register schema, not business logic. The most useful way to read it is by hardware block prefix: `SPI` for shader inputs/exports, `CB` for color buffers/blending, `DB` for depth/stencil, `PA` for rasterization/clip/sample state, and `VGT` for draw/geometry/tessellation/streamout control.

### Chunk 9: `chunk-2ce2b0597539-00009-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.1 hardware. It defines C preprocessor macros for register field shifts and masks, used by driver code to construct, update, or decode 32-bit MMIO/register values safely.

Important visible macro families:

- `CB_COLOR1_*` through `CB_COLOR7_*`: color buffer register fields for render targets, including base addresses, view/mip/slice fields, format/number type/component swap, fast clear, compression, DCC enable/control, CMASK/FMASK/DCC base addresses, clear words, sample/fragment count, swizzle mode, resource type, and alignment flags.
- `CP_*`: command processor fields for EOP/fence writeback, stream-out addresses, primitive/stat counters, scratch registers, append/atomic preop registers, DMA control/command fields, coherency ranges, indirect buffer bases/sizes, completion status, predication, metadata/indirect draw/dispatch/index addresses, and sample status.
- `GRBM_GFX_INDEX`, `RLC_GPM_PERF_COUNT_*`: graphics indexing and RLC GPM performance selector fields.
- `VGT_*`, `IA_MULTI_VGT_PARAM`, `WD_*`: vertex/geometry/index/stream-out and tessellation-related control/address fields.
- `PA_*`: screen extent, stipple, and trap screen debug/control fields.
- `SQ_THREAD_TRACE_*`, `SQC_*`: shader thread trace setup, status, masks, counters, userdata, and shader cache invalidate/writeback fields.
- `GDS_*`: global data share read/write, atomics, resource/GWS/OA controls, counters, and completion fields.
- `SPI_CONFIG_CNTL*`: shader processor interpolation/configuration/resource-management controls.
- `*_PERFCOUNTER*_LO/HI`: many performance counter readout registers across CP, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, RMI, ATC L2, and MC VM L2 blocks.
- The chunk ends mid-definition at `CPG_PERFCOUNTER1_SELECT__CNTR_MOD`, so the visible file fragment is incomplete.

Dependencies are purely textual/preprocessor-level: consumers include this header and use `*_SHIFT` and `*_MASK` constants with register addresses likely defined in companion headers. The macros use `L`-suffixed constants, so call sites should be careful about integer width and unsigned operations when combining high-bit masks such as `0x80000000L`.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. These masks encode exact register layouts for AMD GC 9.1; mistakes directly affect GPU programming, command submission, synchronization, performance profiling, cache coherency, memory addresses, and debug tracing.

Risks and study notes:

- Do not hand-edit casually; the repetitive structure suggests generation from hardware register specs.
- Address fields often start at bit `0x2`, `0x3`, or `0x5`, implying alignment requirements such as 4-byte, 8-byte, or 32-byte aligned addresses.
- Several high address fields are limited to `0x0000FFFFL` or `0x000000FFL`; callers must split GPU addresses exactly as expected by hardware.
- Performance counter `LO/HI` pairs mostly expose raw 32-bit halves; some `HI` fields reserve compare-value bits or only expose 16/31 bits.
- Repeated CB color target blocks are structurally identical across slots 1-7, useful for spotting copy/paste or generator drift.
- Some fields are explicitly marked `OBSOLETE`, `UNUSED`, or `RESERVED`; code should preserve reserved bits unless hardware docs say otherwise.

### Chunk 10: `chunk-2ce2b0597539-00010-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is a generated-style AMD GC 9.1 register bitfield header. It defines preprocessor constants for register field shifts and masks, mostly for graphics command processor, performance monitoring, cache/texture blocks, and RLC power/performance control. There is no executable logic, only `#define` symbols that encode hardware register layout.

Important symbol groups visible here:

- Command processor/perfmon fields: `CPG_*`, `CPC_*`, `CPF_*`, `CP_PERFMON_CNTL`, draw-window/object registers, latency stats, and TC perf counter window selectors.
- Graphics block performance counters: `GRBM_*`, `WD_*`, `IA_*`, `VGT_*`, `PA_SU_*`, `PA_SC_*`, `SPI_*`, `SQ_*`, `SX_*`, `GDS_*`, `TA_*`, `TD_*`, `TCP_*`, `TCC_*`, `TCA_*`, `CB_*`, `DB_*`, `RMI_*`.
- Streaming performance monitor/RLC SPM: `RLC_SPM_*` ring base, ring size, segment size, mux select, per-block sample delay, interrupt, and memory-control fields.
- UTCL2/VM L2 perf counter blocks: `ATC_L2_PERFCOUNTER*_CFG`, `ATC_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER*_CFG`, `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`.
- RLC control and power-management fields: `RLC_CNTL`, `RLC_STAT`, `RLC_SAFE_MODE`, `RLC_GPM_*`, `RLC_PG_*`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_SERDES_*`, `RLC_SRM_*`.

The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the mask. Most fields are 32-bit masks with an `L` suffix. Many perf counter selectors pack multiple counter selects into one register, commonly using selector fields at bit `0x0` and `0xa`, mode fields at `0x18`/`0x1c`, and optional counter/SPM mode fields around `0x14`.

Dependencies are purely preprocessor-level. This header likely pairs with address/register-name headers elsewhere, but this chunk only exposes field layouts. Consumers must combine these masks/shifts with MMIO/register access helpers outside this file.

Integration role is hardware ABI support: these constants define the binary layout used when programming AMD GPU registers. Any mismatch affects performance counter collection, RLC safe mode, power gating, clock gating, SPM ring setup, or status decoding.

Risks and gotchas:

- The chunk starts and ends mid-file; the first visible line is incomplete, and the final `#defin` is truncated.
- Reserved masks are explicitly listed; writers should preserve reserved bits unless hardware documentation says otherwise.
- Several families look repetitive but not identical: selector width differs by block (`0xFF`, `0x1FF`, `0x3FF`), so copy-paste assumptions are risky.
- `TCC_*_SELECT1` and `TCA_*_SELECT1` define `PERF_MODE2` at `0x18` and `PERF_MODE3` at `0x1c`, while some other blocks name mode fields in the opposite textual order. Use the exact macro, not pattern memory.
- `L`-suffixed masks such as `0x80000000L` may be signed depending on C data model; register code should use appropriate unsigned types when combining values.

Study notes: read this as a hardware map, not a normal C API. The useful mental model is register block -> field -> shift/mask. For compiler or binary-tooling research, this file is relevant because it captures fixed bit encodings that driver code later emits to hardware-visible MMIO/register writes.

### Chunk 11: `chunk-2ce2b0597539-00011-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for GC 9.1 graphics hardware. It defines C preprocessor macros for register field shifts and masks, with no functions, types, storage, or runtime logic. The visible portion covers RLC, UTCL1/UTCL2, clock/power gating, and compute-unit clock-control registers.

Important symbols are all `#define` constants following the pattern:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for extracting or setting that field.

The first visible block continues RLC-related definitions, including SRM indexed control/data registers, SRM status/abort, CSIB address/length, SMU command/arguments, CP scheduler fields, general RLC scratch/data registers, UTCL1 control/status/error registers, prewalker trigger/address/size fields, UTCL2 control, light-bulb/power status, deep-sleep control, and interrupt bits. These fields describe low-level GPU control surfaces such as busy flags, VMID/error reporting, page-table prewalking, cache/TLB behavior, and RLC/CP power-management interactions.

The second visible block starts an `addressBlock: gc_pwrdec` section. It defines graphics power/clock gating controls such as `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, `CGTS_TCC_DISABLE`, per-CU `CGTS_CU<n>_*_CTRL_REG` registers, per-CU `TCPI` controls, and broader clock-control registers like `CGTT_SPI_CLK_CTRL`, `CGTT_PC_CLK_CTRL`, `CGTT_BCI_CLK_CTRL`, and `CGTT_VGT_CLK_CTRL`. The repeated CU register definitions cover sub-blocks such as SP, LDS, SQ, TA, SQC, TD, TCPF, and TCPI, with common fields for override, busy override, light-sleep override, and SIMD-busy override.

Dependencies are implicit rather than expressed in this chunk. Consumers are expected to include this header from AMDGPU driver code together with companion register-address headers and helper macros that perform MMIO read/modify/write operations. The macros themselves depend only on the C preprocessor and integer constants; there are no local includes visible in the chunk.

Integration role: this file is part of the hardware ABI boundary between the driver and the GPU. Driver code can use these masks and shifts to compose register values without hard-coding bit positions. The definitions are especially relevant to ASIC-specific initialization, power management, clock gating, RLC firmware coordination, fault diagnostics, and low-level debug paths.

Risks are mostly correctness and synchronization risks. A wrong mask or shift can silently program the wrong hardware bit. Many fields are reserved; driver code should preserve reserved bits unless hardware documentation explicitly says otherwise. Repeated CU definitions are highly mechanical, so copy/paste or generator errors are plausible. Some names contain spelling quirks such as `COMPANSAT` and `RESRVED`; consumers must match the generated macro names exactly. The chunk begins and ends mid-file, so guard macros, includes, neighboring registers, and complete context are not visible.

Study notes: treat this file as data, not algorithmic code. Useful reading strategy is to group macros by register prefix: `RLC_*` for run-list/controller and memory-translation interactions, `CGTS_*` for clock-gating test/status or per-unit controls, and `CGTT_*` for clock tree timing/override controls. When studying call sites, look for these macro names in register writes and check whether code uses the mask alone, shift plus mask, or helper macros that combine both.

### Chunk 12: `chunk-2ce2b0597539-00012-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

Partial view of an AMDGPU ASIC register field header for GC 9.1. The chunk consists entirely of C preprocessor constants defining bit shifts and masks for hardware registers. It has no functions, structs, control flow, includes, or compile-time logic in the visible slice.

Purpose: provide symbolic bitfield definitions used by AMD DRM driver code when programming or decoding GPU registers. Each register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, enabling call sites to build or extract register values without hard-coded bit arithmetic.

Important visible register groups:

- `CGTT_*_CLK_CTRL`, `*_CGTT_*`, and related clock-control registers: define clock-gating timing fields such as `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `CORE_OVERRIDE`, `REG_OVERRIDE`, `MGLS_OVERRIDE`, and block-specific overrides for IA, WD, PA, SC, SQ, SQG, SX, TD, TA, TCPI/TCI/TCPF, GDS, DB, CB, TCC/TCA, CP/CPF/CPC, RLC, RMI, UTCL2, and GCEA.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`: expose per-shader-array CU force-on masks split into `SH0` and `SH1` 16-bit fields.
- `SQ_POWER_THROTTLE` and `SQ_POWER_THROTTLE2`: define power throttling fields such as min/max power, phase offset, max power delta, interval sizing, ratio, and reference-clock selection.
- `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: define SR-IOV virtual-function framebuffer size and offset fields, each split into low/high 16-bit halves.
- VM/IOMMU/ATS fields: `VM_IOMMU_MMIO_CNTRL_1`, `VM_IOMMU_CONTROL_REGISTER`, `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, `VM_PCIE_ATS_CNTL`, and per-VF `VM_PCIE_ATS_CNTL_VF_*` expose enable bits and ATS STU configuration.
- MARC relocation/base/length registers: `MC_VM_MARC_BASE_*`, `MC_VM_MARC_RELOC_*`, and `MC_VM_MARC_LEN_*` define low/high address pieces, enable, readonly, and aligned 4 KiB-style low fields using shift `0xc`.
- Hypervisor and microcode access registers under `gc_hypdec`: `CP_HYP_*_UCODE_ADDR/DATA`, `CP_*_UCODE_ADDR/DATA`, `CP_ME_RAM_*`, `RLC_GPM_UCODE_*`, and `RLC_GPU_IOV_UCODE_*` define microcode address/data windows with address-width masks.
- GRBM selection/remap registers: `GRBM_GFX_INDEX_SR_*`, `GRBM_GFX_CNTL_SR_*`, `GRBM_CAM_*`, and `GRBM_HYP_CAM_*` define instance/shader-engine/queue indexing and broadcast bits.
- RLC GPU IOV registers: define VF enable/mask/doorbell status, scheduler blocks, command execution/status, active function ID, scratch access, F32 control/reset, SDMA preemption state, virtual reset requests, interrupt control, and busy-status bitmaps.
- CAC blocks under `gccacind` and `secacind`: define counter/activity-control registers, weights, accumulators, and override selectors/values for many GC sub-blocks: BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, SPI, SQ, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, EA, RMI, UTCL2 ATCL2/router/VML2/walker.
- SQ debug/wave state under `sqind`: visible fields for `SQ_DEBUG_STS_GLOBAL*`, `SQ_DEBUG_STS_LOCAL`, `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, and a truncated start of `SQ_WAVE_HW_ID`.

Dependencies: visible code depends only on the C preprocessor. Consumers must know the corresponding register addresses from companion headers or tables; this file supplies masks/shifts only. Constants use `L` suffixes and are intended for integer bit operations in kernel C.

Integration role: this is ABI/binary-tooling-relevant register metadata. It encodes the driver’s contract with GC 9.1 hardware register layouts. Driver code can use these definitions with read/modify/write helpers to preserve unrelated bits while changing specific fields.

Risks:

- Manual edits are high risk because a single wrong mask or shift can corrupt hardware programming.
- Many registers share similar field names but differ subtly, such as missing override bits, different reserved ranges, or block-specific fields.
- Several masks include high bit `0x80000000L`; callers should use unsigned-width-safe operations where sign extension could matter.
- Reserved/spare/unused fields are defined, but writing them without hardware guidance may be unsafe.
- The chunk begins and ends mid-file, so include guards, generated provenance, adjacent register definitions, and full `SQ_WAVE_HW_ID` fields are not visible.

Study notes: read these definitions as register layout data, not behavior. The repeated pattern is `value = (field << SHIFT) & MASK`, while extraction is `(reg & MASK) >> SHIFT`. For clock-gating registers, compare both stall override and normal override fields before assuming bit positions are uniform across blocks. For virtualization work, focus on the VF, IOV, ATS, IOMMU, and MARC sections. For debugging wave execution, the SQ wave status/trap fields expose hardware state bits such as halt, trap, validity, ECC error, export readiness, and exception status.

### Chunk 13: `chunk-2ce2b0597539-00013-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`

This chunk is the tail of a generated-style AMDGPU GC 9.1 shader/graphics register mask header. It defines C preprocessor constants for bit shifts and masks used to pack, unpack, and update 32-bit hardware register fields. The visible region starts mid-definition, so the first symbol is truncated and should not be treated as a complete declaration from this chunk alone.

Important visible symbol groups:

- `SQ_WAVE_*`: wavefront state/debug register fields, including hardware IDs, GPR/LDS allocation, instruction buffer status/debug, PC/instruction words, TTMP scratch registers, `M0`, and `EXEC` masks.
- `SQ_INTERRUPT_WORD_*`: interrupt payload layouts for auto, common, and wave interrupt encodings, split into context-ID, high, and low word forms.
- `DIDT_*`: dynamic inductive droop/throttling register fields for multiple graphics blocks:
  - `DIDT_SQ_*`
  - `DIDT_DB_*`
  - `DIDT_TD_*`
  - `DIDT_TCP_*`
  - `DIDT_DBR_*`
- Each DIDT block repeats a common control pattern: enable/reset/clock override, stall control, tuning, auto-release timing, throttle policy, stall patterns, weights, EDC control/status/overflow, rolling power delta, and stall event counters.

Dependencies are purely preprocessor-level: this header provides constants only, with no functions, types, includes, or executable code visible in the chunk. Its consumers are expected to include it alongside register address definitions and use the `__SHIFT`/`__MASK` pairs for MMIO register programming or decoding.

Integration role is hardware ABI support. These macros encode the exact bit layout expected by GC 9.1 hardware, so they are part of the driver’s binary-facing contract with the GPU. They are likely used by low-level AMDGPU register helpers, debug paths, interrupt decoding, power/throttling setup, and shader wave inspection code.

Risks and maintenance notes:

- Values must match the ASIC register spec exactly; a one-bit mask or shift error can silently corrupt hardware programming.
- Many blocks are near-identical but not identical. For example, EDC stall delay widths differ between `SQ`, `DB`, `TD`, `TCP`, and `DBR`, so copy/paste assumptions are risky.
- Reserved or `UNUSED_*` masks are explicitly defined; callers should avoid writing arbitrary values into those fields unless the hardware spec requires it.
- Constants such as `0x80000000L` and `0xFFFFFFFFL` rely on C integer typing behavior; consumers should use appropriate unsigned register types when composing values.
- Since this appears generated, manual edits should be avoided unless synchronized with the source register database.

Study notes: read symbols as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To set a field, shift the field value by `SHIFT`, mask with `MASK`, then merge into the register word. To decode, mask first and shift down. The repeated DIDT sections are best studied by comparing one block fully, then noting per-block deviations in delay fields and status layouts.
