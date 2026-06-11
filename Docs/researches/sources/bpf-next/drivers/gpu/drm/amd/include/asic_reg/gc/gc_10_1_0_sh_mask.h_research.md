# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Chunk count: 18

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00001-of-00018_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00002-of-00018_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00003-of-00018_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00004-of-00018_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00005-of-00018_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00006-of-00018_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00007-of-00018_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00008-of-00018_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00009-of-00018_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00010-of-00018_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00011-of-00018_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00012-of-00018_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00013-of-00018_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00014-of-00018_research.md` |
| 15 | 3670016-3932160 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00015-of-00018_research.md` |
| 16 | 3932160-4194304 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00016-of-00018_research.md` |
| 17 | 4194304-4456448 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00017-of-00018_research.md` |
| 18 | 4456448-4645520 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h/chunk-56a244363d0a-00018-of-00018_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-56a244363d0a-00001-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

**Purpose:**  
Partial generated-style AMDGPU ASIC register mask header for GC 10.1.0, defining bit shifts and masks for SDMA0-related registers. It provides compile-time constants used by C driver code to pack, unpack, set, clear, and test hardware register fields.

**Important symbols/configuration:**  
The file is guarded by `_gc_10_1_0_SH_MASK_HEADER`. Visible definitions follow a consistent convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The chunk covers SDMA0 decode/control/status areas, including power gating, clock control, ring buffer control, indirect buffer control, doorbells, AQL, preemption, mid-command state, perf counters, UTCL1/XNACK/page fault fields, ECC/EDC counters, tiling/hash configuration, and repeated queue contexts such as `GFX`, `PAGE`, and `RLC0` through partial `RLC7`.

**Dependencies:**  
This header has no includes and no executable code. It depends on consumers knowing the matching register address definitions, likely from a sibling `*_d.h` or similar ASIC register header. The `L` suffix on masks makes them C integer constants suitable for bitwise operations in kernel code.

**Integration role:**  
Driver code can combine these masks with register read/write helpers to configure SDMA engines and inspect status. Common use patterns would be shifting values by `__SHIFT`, masking with `MASK`, and preserving unrelated bits during read-modify-write. The repeated `GFX`, `PAGE`, and `RLCn` register families indicate multiple SDMA queue/context channels sharing nearly identical layouts.

**Risks:**  
These constants are hardware ABI: incorrect values can corrupt GPU register programming, break queue setup, mis-handle interrupts, or cause hangs. Many fields control low-level behavior such as power gating, preemption, doorbells, VM invalidation, XNACK/page fault reporting, and ring pointer writeback, so stale or mismatched definitions against the actual ASIC revision are high risk. Because the file is purely macro data, type safety is minimal and consumers must apply masks/shifts correctly.

**Study notes:**  
This chunk is best read as a register-field map, not hand-authored logic. Key clusters to understand are `SDMA0_CNTL` for global SDMA behavior, `SDMA0_STATUS*_REG` for engine state, `SDMA0_UTCL1_*` for virtual memory/page handling, `SDMA0_*_RB_*` and `SDMA0_*_IB_*` for queue execution, and `SDMA0_*_DOORBELL*` for userspace/kernel queue notification. The repeated blocks make comparison useful: most queue families share identical bit layouts, so driver abstractions may index across them while using these per-register names.

### Chunk 2: `chunk-56a244363d0a-00002-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask/shift header for GC 10.1.0 SDMA registers. It contains only preprocessor constants, mapping hardware register fields to `__SHIFT` bit positions and `__MASK` values. The visible portion starts mid-definition for `SDMA0_RLC7_RB_CNTL` and then covers much of the `gc_sdma1_sdma1dec` address block.

Important symbol families include:

- `SDMA0_RLC7_*`: ring buffer, indirect buffer, doorbell, AQL, preemption, watermark, CSA, and mid-command fields for SDMA0 RLC queue 7.
- `SDMA1_*`: global SDMA1 control/status/configuration fields, including power, clock, command control, chicken bits, GB address config, status registers, UTCL1 translation/cache controls, XNACK/page fault reporting, relax ordering, perf counters, interrupt status, tiling/hash config, and IOV violation log fields.
- `SDMA1_GFX_*`, `SDMA1_PAGE_*`, `SDMA1_RLC0_*` through visible `SDMA1_RLC6_*`: repeated queue/register-bank layouts for graphics, page, and RLC queues.

The header’s dependency surface is the C preprocessor. Consumers are expected to combine these masks and shifts with MMIO register access helpers elsewhere, for example by masking field values, shifting into position, or extracting fields from 32-bit register reads. No functions, types, includes, or runtime logic are visible in this chunk.

Integration role: this file is an ABI-like hardware interface map for the AMD DRM driver. Correctness is critical because values correspond directly to GPU register layouts. Register programming for SDMA queue setup uses fields such as `RB_ENABLE`, `RB_SIZE`, `RB_VMID`, `RPTR_WRITEBACK_ENABLE`, `DOORBELL_OFFSET`, `IB_ENABLE`, and base-address masks. Fault/debug paths can use status and XNACK/page-fault masks such as `SDMA1_UTCL1_RD_STATUS__PAGE_FAULT_MASK`, `SDMA1_UTCL1_WR_STATUS__WR_XNACK_TIMEOUT_MASK`, and `SDMA1_STATUS_REG__IDLE_MASK`.

Risks: the data is highly repetitive, so copy/paste or generator mistakes can silently misprogram hardware. Several address fields intentionally mask alignment bits, such as low-address masks ending in `...FFFCL` or `...FFE0L`; callers must supply properly aligned addresses before shifting/masking. Some definitions expose reserved fields, and writing those blindly could be unsafe. The chunk is incomplete at both ends, so full register coverage and header guards cannot be verified here.

Study notes: recognize the naming pattern as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Queue families share nearly identical layouts, which helps compare GFX/PAGE/RLC queues. Focus on SDMA ring setup fields first, then status/fault fields, then performance/debug counters.

### Chunk 3: `chunk-56a244363d0a-00003-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 10.1.0. It defines `#define` constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion is purely preprocessor data: no functions, types, includes, or executable logic appear in this chunk.

Important visible register groups include SDMA1 RLC contexts, GRBM, CP/CPC/CPF, VGT/IA/WD/GE, and PA/SC/CL/PH blocks. The SDMA section covers `SDMA1_RLC6_*` and `SDMA1_RLC7_*` ring-buffer, indirect-buffer, doorbell, watermark, context status, preemption, AQL, and mid-command state fields. GRBM fields expose global graphics busy/status, soft reset, read/write/IOV error reporting, interrupt control, scratch registers, power control, and per-shader-engine status masks. CP/CPC/CPF fields expose command processor busy/stall diagnostics, queue thresholds, ring/read/write pointers, instruction pointers, micro-engine control, scratch access, and command data/index registers. The PA/VGT-related section defines geometry, primitive assembly, cache invalidation, UTCL1 fault/retry/PRT status, binning/event controls, FIFO sizes, and pipeline enhancement knobs.

This header depends on matching address/register offset headers elsewhere: the masks here identify bit positions but not register addresses. Consumers in the AMDGPU DRM driver likely combine these constants with register read/write helpers and ASIC-specific register offset definitions to configure hardware, poll idle/busy state, decode errors, perform resets, and program graphics/compute queues.

Risks are typical for hardware ABI headers: a wrong mask or shift silently writes the wrong hardware bit, which can break GPU initialization, scheduling, reset, VM fault handling, performance counters, or command submission. Some masks cover multi-bit fields and reserved/ECO fields; callers must preserve unrelated bits with read-modify-write operations. Several fields control resets, halts, cache invalidation, preemption, doorbells, and privileged/non-privileged behavior, so misuse can hang the GPU or affect isolation. The chunk starts mid-definition and ends mid-definition, so file guards, includes, earlier SDMA context definitions, and the completion of `PA_SC_TILE_STEERING_CREST_OVERRIDE` are not visible.

Study notes: treat this file as register metadata, not driver logic. Learn the naming convention first, then trace a register name into driver code that uses `FIELD_PREP`, `REG_SET_FIELD`, or similar helpers. For debugging, the status and stalled-stat masks are especially useful because they map raw register dumps to hardware units such as GRBM, CP, CPC, CPF, SDMA, VGT, PA, and UTCL1.

### Chunk 4: `chunk-56a244363d0a-00004-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style hardware register bitfield header for AMD GC 10.1.0 shader/graphics blocks. It defines C preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The chunk is partial: it begins mid-definition near `PA_SC_TILE_STEERING_CREST_OVERRIDE` and ends mid-`GB_TILE_MODE24`.

Important visible address blocks:

- `gc_sqdec`: shader queue/configuration, SQC cache controls, LDS config, shader memory bases/config, trap/watchpoint registers, thread trace setup/status, SQ indirect access, commands, EDC counters, UTCL0 controls/status for SQG/SQC I-cache/D-cache.
- `gc_shsdec`: shader/SPI/SX controls, wave limits/lifetime counters, SPI load-balancer counters, trap screen base/mask registers, export/scoreboard buffer sizing.
- `gc_tpdec`: texture/data path controls, sampler/no-filter clock controls, texture address/control/status, deterministic sampling/format behavior flags.
- `gc_gdsdec`: global data share configuration, busy/protection fault status, VM protection fault reporting, EDC counters, DSM/error-injection controls.
- `gc_rbdec`: render backend/depth buffer debug and control registers, DB FIFO/watermark/cache/flush controls, RB redundancy/backend disable, GB address/tile mode layout registers.

Notable symbol groups:

- Control/config registers: `SQ_CONFIG`, `SQC_CONFIG`, `SH_MEM_CONFIG`, `SPI_CONFIG_CNTL`, `TD_CNTL`, `TA_CNTL_AUX`, `DB_DEBUG*`, `GB_ADDR_CONFIG`.
- Status/fault registers: `SQG_STATUS`, `SQG_UTCL0_STATUS`, `TD_STATUS`, `TA_STATUS`, `GDS_CNTL_STATUS`, `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`.
- Debug/trace/perf registers: `SQ_THREAD_TRACE_*`, `SQ_LB_*`, `SPI_LB_*`, `SPI_WF_LIFETIME_*`.
- Error-detection/error-injection registers: `SQ_EDC_*`, `SPI_EDC_CNT`, `GDS_EDC_*`, `*_DSM_CNTL`, `*_DSM_CNTL2`.
- Address/layout registers: `SH_MEM_BASES`, `SQ_SHADER_TBA/TMA_*`, `SQ_WATCH*`, `GB_ADDR_CONFIG`, `GB_TILE_MODE0` through visible `GB_TILE_MODE24`.

Dependencies are minimal at source level: this chunk contains only macro definitions and comments, with no visible includes, types, functions, structs, or build logic. Consumers must combine these masks/shifts with register address headers and MMIO/register helper code elsewhere.

Integration role: these constants are ABI/binary-tooling-relevant because they encode the exact bit layout used to program GPU hardware registers. Kernel driver code can use them to compose register values, extract hardware status fields, configure tracing/debug behavior, set cache/TLB policy, handle faults, and program graphics memory tiling.

Risks:

- Values are hardware-generation-specific; using them with another GC/IP version can silently program wrong bits.
- Many fields are reserved/unused but still exposed as masks; writing nonzero reserved bits can be unsafe unless hardware documentation requires it.
- Masks with high bits use `L` suffix; code should ensure operations occur on suitably wide unsigned types to avoid signedness surprises.
- Repeated patterned definitions such as `GB_TILE_MODE*`, `SPI_WF_LIFETIME_*`, and `SQ_WATCH*` are easy to edit inconsistently by hand.
- The chunk is incomplete, so include guards, license text, register address pairings, and later tile-mode definitions are not visible here.

Study notes: read this as a register schema, not executable logic. For any field, the usable value is normally prepared as `(value << SHIFT) & MASK`, then ORed into the target register value. The address block comments are the main map for understanding which GPU subsystem owns each register family.

### Chunk 5: `chunk-56a244363d0a-00005-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 10.1.0. It defines preprocessor constants for register field shifts and masks, not executable logic. The visible portion covers graphics tiling, color buffer hardware controls, GCEA/SDP address decode and credit controls, RMI routing/status/control registers, PMM/GCR controls, UTCL1 controls, ATC L2 controls, and GCVM L2/context controls.

Important symbols are the repeated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. Examples include `GB_TILE_MODE25..31` tile layout fields, `GB_MACROTILE_MODE0..15` bank geometry fields, `CB_HW_CONTROL*` color-buffer tuning and workaround bits, `GC_USER_RB_BACKEND_DISABLE`, `GCEA_*` address decode/credit/perf/error-injection controls, `RMI_*` request-memory-interface routing and status fields, `GCR_*` global cache request controls, `UTCL1_CTRL`, `GC_ATC_L2_*`, and `GCVM_L2_*` virtual-memory L2/cache/protection-fault fields. Values are hex integer constants with `L` suffix and are intended for bit extraction, insertion, or register programming.

There are no includes, types, functions, or direct dependencies visible in this chunk. Its integration role is as a low-level ABI/hardware-description surface consumed by AMDGPU driver code and related register access helpers. It must align exactly with the corresponding register address header and hardware specification; these masks and shifts are the contract used when composing MMIO register values.

Risk is mainly correctness drift: a single wrong shift or mask can silently program unrelated hardware bits. Several registers contain fault, cache invalidation, VMID, parity, error-injection, clock-gating, and redundancy controls, so misuse could cause hangs, lost faults, bad VM translations, or disabled diagnostics. The file is also highly repetitive and likely generated, so manual edits are risky unless synchronized with the source register database.

Study notes: read macro names structurally: prefix is the register, middle is the field, suffix is either `__SHIFT` or `_MASK`. Multi-register families often share identical layouts, such as `GB_MACROTILE_MODE0..15` and `GCVM_CONTEXT0/1_CNTL`; this suggests table-driven use elsewhere. For debugging, pair these masks with the matching register address definitions and search for exact macro names in driver code to see which fields are actively programmed versus only documented.

### Chunk 6: `chunk-56a244363d0a-00006-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 10.1.0. It defines `#define` constants for register field shifts and masks, with no functions, types, includes, or executable logic visible. The content is ABI/hardware-interface relevant because these constants encode exact bit positions used by AMDGPU driver code when programming GPU MMIO registers.

Important symbol families visible:

- `GCVM_CONTEXT{2..15}_CNTL`: per-VM-context control fields for enabling contexts, page-table depth/block size, retry behavior, and protection-fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- `GCVM_CONTEXTS_DISABLE`: one-bit disable masks for VM contexts `0..15`.
- `GCVM_INVALIDATE_ENG{0..17}_SEM`: per-invalidation-engine semaphore bit.
- `GCVM_INVALIDATE_ENG{0..17}_REQ`: per-VMID invalidate request bitmap plus flush controls such as `FLUSH_TYPE`, L2 PTE/PDE invalidation, L1 PTE invalidation, clearing protection fault status address, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG{0..17}_ACK`: per-VMID invalidate acknowledgement plus semaphore acknowledgement.
- `GCVM_INVALIDATE_ENG{0..17}_ADDR_RANGE_{LO32,HI32}`: logical page address range fields for invalidate operations.
- `GCVM_CONTEXT{0..15}_PAGE_TABLE_BASE_ADDR_{LO32,HI32}`: full 64-bit page-directory-entry base address fields split into low/high 32-bit registers.
- `GCVM_CONTEXT{0..15}_PAGE_TABLE_START_ADDR_{LO32,HI32}` and `END_ADDR_{LO32,HI32}`: logical page-number bounds, with high fields limited to 4 bits.
- `GCMC_*`: VM northbridge/MMIO, frame-buffer, aperture, steering, virtualization reset, cacheable DRAM, APT, and local HBM address fields.
- `GCEA_*`: DRAM client-to-group maps, group-to-VC maps, lazy accumulation, CAM depth/reorder controls, page burst limits, priority/urgency/quantization controls, address normalization, DRAM hole, bank/channel decode, hashing, harvesting, and address decode fields.

Dependencies are implicit: consumers need the corresponding register address header and AMDGPU register access helpers to apply these masks/shifts. This file supplies only field layout metadata; it does not define register offsets, helper macros, or validation.

Integration role: driver code can compose or extract register values by shifting values by `__SHIFT` and masking with `__MASK`. The repeated per-context and per-engine definitions support loops or macro-generated code elsewhere, but this chunk itself uses fully expanded names.

Risks and study notes:

- Treat constants as hardware contract values. A wrong mask or shift can corrupt VM setup, TLB invalidation, fault handling, memory aperture configuration, or DRAM address decoding.
- Many fields are repeated with only context/engine indices changed; copy-paste edits are high risk.
- Masks ending in `L` assume C integer constant sizing conventions; consumers should avoid signed overflow assumptions when using high-bit masks like `0x80000000L` or `0xC0000000L`.
- The chunk begins mid-definition and ends mid-prefix at `//GCEA_ADDRDEC1_`, so surrounding include guards, license, generator provenance, register address definitions, and remaining fields are not visible here.
- For compiler/backend study, this is a dense macro corpus: preprocessing expands symbolic hardware names into integer constants, with no type safety or scope. Static analysis should parse macro names structurally rather than infer semantics from C declarations.

### Chunk 7: `chunk-56a244363d0a-00007-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated hardware-definition header for AMD GC 10.1.0. It exposes `#define` bitfield `__SHIFT` and `__MASK` constants for MMIO registers, not executable logic. The visible ranges cover several hardware blocks: `GCEA_*` address-decode / IO arbitration registers, `TCP_*` and `TCI_*` cache-control/status registers, `SPI_SHADER_*` stage-programming registers for graphics shaders, and `COMPUTE_*` dispatch/programming registers for compute queues.

Important symbol families:
- `GCEA_ADDRDEC1_*`: DRAM address mapping fields such as bank groups, rows, columns, bank selection, row/column selectors, and row-mapping inversion controls. These look like memory-controller address decode knobs split across chip-select groups (`CS01`, `CS23`, `SECCS01`, `SECCS23`).
- `GCEA_IO_*` and `GCEA_SDP_*`: client-to-group maps, combine-flush timers, burst limits, aging/urgency/fixed priority coefficients, urgency masking per CID, priority quantization thresholds, and SDP arbitration/credit/tag reservation settings. This is the policy layer for grouping memory/IO clients and scheduling bandwidth.
- `TCP_*` / `TCI_*`: cache invalidate/status/control, hash control, EDC counters, and invalidation/credit controls for texture/cache pipeline blocks.
- `SPI_SHADER_PGM_*`, `SPI_SHADER_USER_DATA_*`, `SPI_SHADER_REQ_CTRL_*`, `SPI_SHADER_PREF_PRI_*`: per-stage register layouts for PS/VS/GS/ES/HS/LS and merged pipeline modes (`ESGS`, `LSHS`). Visible fields describe shader code base addresses, resource sizing (`VGPRS`, `SGPRS`, LDS, shared VGPRs), exception/trap bits, CU enable masks, wave limits, and scheduling/preference accumulators.
- `COMPUTE_*`: compute-dispatch initiator flags, grid/thread dimensions, shader program base/resource registers, VMID, CU/thread management per shader engine, scratch/tmp ring sizing, relaunch/restore state, and user-data registers. These are the queue packet / compute program interface definitions.

Dependencies and integration role:
- This header is a pure bitfield vocabulary layer. It is meant to be consumed by low-level driver code that reads/writes the corresponding registers and composes values with shifts/masks.
- It likely pairs with register-address headers for the same ASIC generation; by itself it does not identify register offsets or provide helpers.
- Because these constants encode the hardware programming interface, they are ABI-like with respect to the GPU: any mismatch propagates directly into incorrect register programming.

Risks:
- The file is highly repetition-heavy; stage-specific and read/write variants differ by only names, so copy-generation errors are hard to spot manually.
- There are many enable bits and packed resource-size fields (`USER_SGPR`, `EXCP_EN`, `LDS_SIZE`, `SHARED_VGPR_CNT`, CU masks). A wrong shift or mask would silently misprogram hardware rather than fail at compile time.
- Some fields are marked `RESERVED`; downstream code must preserve or avoid setting them unless hardware documentation explicitly allows it.
- This chunk is only a partial view and ends mid-definition (`COMPUTE_USER_DATA_1`), so any study of coverage/completeness must defer to the full file.

Study notes:
- Read this as grouped register schemas, not as algorithms.
- The repeated naming convention is reliable: `REGISTER__FIELD__SHIFT` gives bit position, `REGISTER__FIELD_MASK` gives the packed field mask.
- The most semantically important areas in this chunk are shader resource descriptors and compute-dispatch registers, since they directly describe how graphics/compute programs are launched and constrained.
- For reverse engineering or driver tracing, focus first on `SPI_SHADER_PGM_RSRC*`, `COMPUTE_PGM_RSRC*`, `COMPUTE_DISPATCH_INITIATOR`, and the `GCEA_IO_*` priority/urgency controls; they are the highest-signal control surfaces visible here.

### Chunk 8: `chunk-56a244363d0a-00008-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 10.1.0. It defines `#define` constants for register field shifts and masks, mostly for command processor (`CP*`, `CPC*`, `CPG*`, `CPF*`) and shader processor input (`SPI*`) hardware blocks. The file is not executable logic; it is ABI-adjacent hardware interface data used by driver code to compose, decode, and validate MMIO/register values.

Important visible symbol families:

- `COMPUTE_USER_DATA_1` through `COMPUTE_USER_DATA_15`: full 32-bit `DATA` fields for compute user data registers.
- `CP_RB*`, `CP_GFX_HQD*`, `CP_GFX_MQD*`: graphics ring buffer, hardware queue descriptor, MQD base/control, read/write pointers, doorbells, VMID, active/mapped state, queue priority, quantum, dequeue, and queue manager controls.
- `CP_INT_*`, `CP_ME*_PIPE*_INT_*`, `CPC_INT_*`: interrupt enable/status/debug bit definitions for graphics rings and MEC/CPC pipes. Many fields repeat with consistent bit positions for `GPF`, `PRIV_REG`, `OPCODE_ERROR`, timestamp, reserved-bit error, generic interrupts, ECC, dequeue, and query status.
- `CP*_UTCL1_*`: UTCL1 control/status/error fields for cache/TLB fault, retry, PRT detection, bypass, invalidate, snoop, drop mode, and XNACK retry timing.
- `CP_DMA_WATCH*`: DMA watchpoint address, mask, control, and status fields, including VMID matching and read/write watch enables.
- `CP_VMID_*`: VMID reset, preempt, and status fields.
- `CP_PWR_CNTL`, `CP_MEM_SLP_CNTL`, `CP_SOFT_RESET_CNTL`, `CP_SD_CNTL`: power, memory sleep, soft reset, and shader/debug enable-style control masks.
- `SPI_ARB_*`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_GDBG_*`, `SPI_RESOURCE_RESERVE_CU_*`: SPI arbitration, workload pipe percentages, graphics debug wave/trap controls, compute queue reset, and per-CU resource reservation masks.

Dependencies are implicit: consumers must combine these masks with matching register address definitions from companion AMD ASIC register headers. The naming convention is the contract: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code can use these to shift values into place or extract fields from register reads.

Integration role: this header sits below higher-level AMDGPU initialization, scheduling, ring, interrupt, reset, and debugging code. It provides exact bit positions for programming queue descriptors, ring buffers, doorbells, preemption/suspend state, ECC/error reporting, VMID control, and SPI debug/resource knobs on GC 10.1.0 hardware.

Risks:

- The chunk begins mid-definition, so surrounding include guards, license text, earlier register blocks, and the complete trailing `SPI_RESOURCE_RESERVE_CU_6` definition are not visible.
- These constants are hardware ABI: incorrect masks or shifts can silently corrupt register programming.
- Several similar register families differ subtly, for example `CP_RB0_CNTL` versus `CP_RB_CNTL`/`CP_RB1_CNTL`/`CP_RB2_CNTL`, and `CP_INT_STATUS_RING0` uses `GCNTX_BUSY_INT_STAT` while other variants use `CNTX_BUSY_INT_STAT`.
- Some fields are marked `RESERVED` but still have masks; callers should avoid writing nonzero values unless existing hardware documentation or driver code requires it.
- Masks use `L` suffix constants; consumers should be careful about signedness and width in expressions, especially for high-bit masks like `0x80000000L`.

Study notes: treat this file as register metadata, not policy. The most useful way to read it is by subsystem: ring/HQD setup, interrupt handling, VMID/preemption, UTCL1 error handling, and SPI debug/resource controls. Repeated field layouts reveal shared hardware patterns, but small naming and mask differences matter and should be checked against the exact register being programmed.

### Chunk 9: `chunk-56a244363d0a-00009-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

**Purpose:** This chunk is a C preprocessor register bitfield mask/shift header for AMD GC 10.1.0 GPU registers. It defines symbolic `#define`s for extracting or composing fields inside 32-bit hardware registers. No functions, structs, enums, includes, or executable logic are visible in this chunk.

**Important symbols/configuration:** The dominant pattern is:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for that field.
- Repeated register families for per-CU and per-VMID hardware state.

Visible register groups include:

- `SPI_RESOURCE_RESERVE_CU_*` and `SPI_RESOURCE_RESERVE_EN_CU_*`: shader processor resource reservation fields for VGPR, SGPR, LDS, waves, barriers, enable bits, type masks, queue masks, and reserve-only mode.
- `SPI_COMPUTE_WF_CTX_SAVE`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`: compute wavefront save, arbitration, allocation throttling, and shader resource limit controls.
- `CP_HPD_*`, `CP_HQD_*`, `CP_MQD_*`: command processor queue, MQD, doorbell, pointer, offload, semaphore, AQL, EOP, context-save, VMID, and dequeue/status fields.
- `DIDT_*`, `GC_CAC_*`, `GC_DIDT_*`, `GC_EDC_*`, `GC_THROTTLE_*`: power/current accounting, dynamic inductive droop/throttling, EDC counters and controls.
- `TCP_*`: texture cache watchpoints, UTCL0 control/status, and performance counter filter fields.
- `GDS_*`: global data share VMID base/size, GWS allocation/reset, ordered append masks, context-switch counters/status.
- `DB_*`, `PA_SC_*`, `CB_*`, `COHER_*`, `TA_BC_*`: depth buffer, stencil, HTILE, scissor/viewport, render masks, cache policy, and base-address fields.

**Dependencies:** This chunk depends only on the C preprocessor and integer literal semantics. The `L` suffix makes masks long integer constants. Actual register addresses, access helpers, write/read macros, and consumers are not visible here.

**Integration role:** This header is meant to be included by low-level AMD GPU driver code that programs GC hardware registers. The symbols let driver code avoid hard-coded bit constants when building MMIO register values or decoding register state.

**Risks:** The file is mechanically repetitive and likely generated; hand edits would be error-prone. Field names such as `TYPE_MASK_MASK` are awkward but intentional under the naming convention. Reserved/unused fields are exposed as masks, so consumers must know which bits are safe to write. Mask/shift mismatches would silently corrupt hardware programming.

**Study notes:** For compiler/preprocessor study, this is a dense macro-only header: useful for testing tokenization, macro table size, long identifier handling, numeric literal parsing, and include-time performance. It has no control flow or type-checking behavior in the visible chunk.

### Chunk 10: `chunk-56a244363d0a-00010-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 10.1.0 graphics/shader hardware. It contains only C preprocessor `#define`s mapping register fields to bit shifts and masks, with no functions, types, control flow, or include dependencies visible.

Important symbols are organized by register comment blocks. The visible range covers viewport/scissor and depth state (`PA_SC_VPORT_SCISSOR_*`, `PA_SC_VPORT_ZMIN/ZMAX_*`, `PA_CL_VPORT_*`), raster/tile steering (`PA_SC_RASTER_CONFIG`, `PA_SC_TILE_STEERING_OVERRIDE`), command processor IDs (`CP_PIPEID`, `CP_RINGID`, `CP_VMID`), shader interpolation/input state (`SPI_PS_INPUT_CNTL_0` through `_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`), shader export formats (`SPI_SHADER_*_FORMAT`), color/depth/blend state (`CB_*`, `DB_*`, `SX_*`), draw/index registers (`VGT_*`), clipping/rasterization controls (`PA_CL_*`, `PA_SU_*`, `PA_SC_*`), and tessellation/geometry state (`VGT_HOS_*`, `VGT_GROUP_*`, `VGT_GS_MODE`).

The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the corresponding bit mask. Many repeated register arrays share identical layouts, such as 16 viewport Z min/max registers, 16 viewport transform groups, 32 pixel shader input controls, 8 MRT blend optimization registers, and 8 color blend controls. Full-width data registers use shift `0x0` and mask `0xFFFFFFFFL`.

This file’s integration role is hardware ABI support inside the AMD DRM driver: other C sources can compose, extract, or validate register values without hardcoding magic bit positions. The header is especially relevant to command packet construction, GPU state programming, shader setup, render target blending, rasterization, clipping, depth/stencil behavior, and draw initiation.

Risks are typical for register definition headers: any incorrect mask or shift silently programs the wrong hardware bits. Repeated blocks increase copy/paste or generation-risk, and some fields include reserved names in `VGT_GS_MODE`, meaning callers must avoid treating all exposed fields as normal programmable options without hardware documentation. The `L` suffix makes constants signed-long typed on some platforms; use with fixed-width unsigned values should be done carefully in consuming code.

Study notes: read these definitions as data, not behavior. Pair each `*_MASK` with its `*_SHIFT` when constructing values, and preserve unrelated bits during read-modify-write operations. The visible chunk suggests this header is part of a much larger register map; exact register addresses and consumers are not present here, so usage and valid enum values cannot be determined from this chunk alone.

### Chunk 11: `chunk-56a244363d0a-00011-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the `gc_10_1_0` graphics core. It defines C preprocessor constants for register field shifts and masks, used by driver code to pack, unpack, and modify memory-mapped hardware register values.

Important symbol pattern: every register field is represented as:

```c
#define REGISTER__FIELD__SHIFT 0x...
#define REGISTER__FIELD_MASK   0x...
```

The visible chunk covers several graphics pipeline blocks:

- Geometry/input assembly and shader-stage control:
  - `VGT_GS_ONCHIP_CNTL`
  - `VGT_GS_PER_ES`, `VGT_ES_PER_GS`, `VGT_GS_PER_VS`
  - `VGT_GS_OUT_PRIM_TYPE`
  - `VGT_DMA_INDEX_TYPE`
  - `VGT_PRIMITIVEID_EN`
  - `IA_MULTI_VGT_PARAM`
  - `VGT_SHADER_STAGES_EN`
  - `VGT_LS_HS_CONFIG`
  - `VGT_TF_PARAM`
- Rasterization and scan conversion:
  - `PA_SC_MODE_CNTL_0`
  - `PA_SC_MODE_CNTL_1`
  - `PA_SC_LINE_CNTL`
  - `PA_SC_AA_CONFIG`
  - `PA_SC_AA_SAMPLE_LOCS_*`
  - `PA_SC_AA_MASK_*`
  - `PA_SC_BINNER_CNTL_*`
  - `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`
  - `PA_SC_NGG_MODE_CNTL`
- Depth/stencil and polygon offset:
  - `DB_HTILE_SURFACE`
  - `DB_SRESULTS_COMPARE_STATE*`
  - `DB_PRELOAD_CONTROL`
  - `DB_ALPHA_TO_MASK`
  - `PA_SU_POLY_OFFSET_*`
- Streamout and primitive counters:
  - `VGT_STRMOUT_*`
  - `CP_NUM_PRIM_WRITTEN_COUNT*`
  - `CP_NUM_PRIM_NEEDED_COUNT*`
- Color buffer target state for render targets 0 through 7:
  - `CB_COLOR{0..7}_BASE`
  - `CB_COLOR{0..7}_PITCH`
  - `CB_COLOR{0..7}_SLICE`
  - `CB_COLOR{0..7}_VIEW`
  - `CB_COLOR{0..7}_INFO`
  - `CB_COLOR{0..7}_ATTRIB`
  - `CB_COLOR{0..7}_DCC_CONTROL`
  - `CB_COLOR{0..7}_CMASK`
  - `CB_COLOR{0..7}_FMASK`
  - `CB_COLOR{0..7}_DCC_BASE`
  - corresponding `_BASE_EXT`, `_ATTRIB2`, and `_ATTRIB3` definitions
- Command processor / graphics microcode-visible registers under `addressBlock: gc_gfxudec`:
  - `CP_EOP_DONE_*`
  - `CP_STREAM_OUT_*`
  - `CP_PIPE_STATS_*`
  - `CP_VGT_*_COUNT_*`
  - `CP_SC_PSINVOC_COUNT*`
  - `SCRATCH_REG*`
  - `CP_APPEND_*`
  - `CP_*ATOMIC*_PREOP_*`
  - `CP_ME_MC_*`
  - semaphore/wait registers such as `CP_SIG_SEM_ADDR_*`, `CP_WAIT_REG_MEM_TIMEOUT`, `CP_WAIT_SEM_ADDR_*`

Dependencies are purely compile-time C macro dependencies. The file does not define functions, structs, enums, includes, or runtime logic in this chunk. Its consumers are expected to combine these masks and shifts with register address headers and register write/read helpers elsewhere in the AMD DRM driver.

Integration role: this header is ABI/binary-tooling-relevant because each constant encodes hardware-visible bit layout. Driver command submission, ring programming, render-target setup, streamout, MSAA, NGG, tessellation, semaphore, counter, and cache-policy programming may depend on these exact values. A wrong mask or shift can silently program the wrong hardware field.

Risks:

- The constants are dense and repetitive; copy/paste or generator errors are hard to notice by inspection.
- Several fields use full-width masks such as `0xFFFFFFFFL`, so callers must know whether the register value is raw integer data, address data, or encoded control bits.
- Address fields often start at bit 2 or bit 3, for example `*_ADDR_LO__SHIFT 0x2` and masks like `0xFFFFFFFCL` or `0xFFFFFFF8L`; callers must pass aligned addresses and avoid double-shifting.
- Repeated render-target blocks `CB_COLOR0` through `CB_COLOR7` should stay structurally identical unless hardware documentation says otherwise.
- Fields named `RESERVED`, `OBSOLETE`, or `DEPRECATED` are still defined; writing them casually may be unsafe even though masks exist.
- The provided chunk ends mid-definition at `#defi`, so this is only a partial view of the source file.

Study notes:

- Treat this as authoritative register metadata, not business logic.
- Pair this file with the corresponding register-address header before trying to understand actual MMIO programming.
- When reading call sites, look for helpers that use `FIELD_MASK`, `FIELD_PREP`, `REG_SET_FIELD`, or AMD-specific macros to apply these `__SHIFT` and `_MASK` values.
- For debugging command streams, the `CP_*`, `VGT_*`, `PA_SC_*`, `DB_*`, and `CB_COLOR*` names map directly to GPU pipeline domains: command processor, geometry/vertex generation, scan converter/rasterizer, depth buffer, and color buffer.

### Chunk 12: `chunk-56a244363d0a-00012-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

Partial view of a generated AMDGPU GC 10.1.0 register bitfield mask header. This chunk contains only preprocessor `#define`s for register field shifts and masks; there are no functions, types, includes, or executable logic visible. It begins mid-definition and ends mid-definition, so file guards, generation metadata, and surrounding register groups are not visible.

Purpose: provide symbolic bit positions and masks for programming/decoding AMD graphics core hardware registers. Consumers can compose register values by shifting fields with `__SHIFT` constants and isolating fields with `__MASK` constants.

Important visible register groups include:

- CP command processor and DMA/coherency registers: `CP_DMA_*`, `CP_COHER_*`, `CP_ME_COHER_*`, `CP_PFP_*`, `CP_IB*`, `CP_CE_*`, `CP_DB_*`, `CP_EOP_DONE_*`.
- Draw/dispatch and geometry setup registers: `CP_DRAW_INDX_INDR_ADDR*`, `CP_DISPATCH_INDR_ADDR*`, `CP_INDEX_*`, `VGT_*`, `GE_*`, `WD_*`, `IA_MULTI_VGT_PARAM_PIPED`.
- Cache and synchronization controls: `CP_COHER_CNTL`, `SQC_CACHES`, `SQC_WRITEBACK`, `GL1C_*`, `GL2C_*`.
- Performance/status/debug counters: `RLC_GPM_PERF_COUNT_*`, `CP_SAMPLE_STATUS`, `DB_OCCLUSION_COUNT*`, `DB_ZPASS_COUNT*`, `GUS_PERFCOUNTER*`.
- GDS/GWS/OA atomics and resource state: `GDS_RD_*`, `GDS_WR_*`, `GDS_ATOM_*`, `GDS_GWS_*`, `GDS_OA_*`.
- MES micro-engine registers under `addressBlock: gc_cprs64dec`: `CP_MES_*` instruction pointers, interrupt state, scratch/status CSRs, doorbell controls, process quantum, GP registers, and debug/control fields.
- GUS, GL1, CH, and GL2 address blocks: arbitration, priority/QoS, burst, credits, latency sampling, L1/L2 cache controls, status, and error fields.

Dependencies are implicit C preprocessor usage only. The values use `L`-suffixed integer constants, so downstream code must handle signedness/width carefully when masks cover bit 31, e.g. `0x80000000L`, especially on platforms where `long` width differs. In kernel code this is usually consumed as register-width arithmetic, but the header itself does not enforce types.

Integration role: this header is ABI/binary-tooling relevant because the constants map directly to hardware register layouts. AMDGPU driver code, register dumps, firmware setup paths, debug tooling, and packet/register programming helpers can use these names to avoid hard-coded bit numbers. The address block comments segment generated definitions by hardware decoder/register block but do not define addresses here; this file appears to be the mask companion to separate offset/address headers.

Risks and gotchas:

- Generated register headers are brittle: changing a mask or shift silently changes hardware programming behavior.
- Several fields encode reserved/unused bits, such as `RSVD`, `RESERVED`, or `UNUSED`; writes should preserve documented reset/reserved behavior unless the matching hardware spec says otherwise.
- Some visible names appear typo-preserving from hardware XML/specs, e.g. `SRC_VOLATLE`, `Z_PASS_ACITVE`, `CP_MES_TSELCT_*`, `CP_MES_TDATA3_HIH`; consumers must use exact names.
- Full-width masks like `0xFFFFFFFFL` and high-bit masks should be treated as 32-bit register fields, not host-native signed integers.
- The chunk boundary cuts off `GL2C_LB_CTR_CTRL__PERF_CNTR_EN_OVERRIDE__SHIFT`, so analysis of that register is incomplete.

Study notes: read this file together with the corresponding GC 10.1.0 offset header and any register access helpers/macros. The repeated `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK` pattern is the key convention: mask first to clear/isolate bits, shift field values into place, and avoid assuming semantic enum values unless defined elsewhere.

### Chunk 13: `chunk-56a244363d0a-00013-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style C header fragment defining bit shifts and masks for AMD GC 10.1.0 graphics-register fields. It contains no functions or data structures, only `#define` constants used to compose, extract, or validate MMIO register values elsewhere in the AMD DRM driver.

Important symbol groups visible here:

- `GL2C_LB_*`, `GL2A_*`, `GL2_PIPE_STEER_*`: GL2/L2 cache, address-match, priority, control, load-balancer, and pipe steering fields. These expose full-width data fields, enable/control bits, and 3-bit pipe-to-channel routing fields.
- `*_PERFCOUNTER*_LO` / `*_HI`: low/high halves of performance counters across many GPU blocks: `CPG`, `CPC`, `CPF`, `GRBM`, `GE`, `PA_SU`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CHCG`, `CB`, `DB`, `RLC`, `RMI`, `UTCL1`, `GCR`, `PA_PH`, `GL1A`, `CHA`, and `GUS`.
- `*_PERFCOUNTER*_SELECT` / `SELECT1`: event-selection fields, usually with `PERF_SEL`, secondary selectors, counter mode fields, SPM mode fields, and perf mode fields. Common layouts use 10-bit selector masks such as `0x000003FFL`, though some blocks use narrower masks such as `TA`/`TD` 8-bit selectors or `SQ` 9-bit selectors.
- `CP_PERFMON_CNTL`: global command processor perf monitor state, SPM state, enable mode, and sample enable bits.
- `CPF/CPG/CPC_LATENCY_STATS_*` and `*_TC_PERF_COUNTER_WINDOW_SELECT`: indexed control registers with high-bit `ENABLE`, `CLEAR`, or `ALWAYS` controls.
- `CP_DRAW_*`: draw-window/object counters and masks, likely used to scope perf collection to draw windows or object ranges.
- `GRBM_PERFCOUNTER*_SELECT` and `GRBM_SE*_PERFCOUNTER_SELECT`: global and shader-engine-specific busy/user-defined mask fields for GPU blocks.
- `RLC_SPM_*`: streaming performance monitor ring, mux select, skew, sample delay, accumulator RAM, status, control, mode, and threshold fields.

Dependencies are purely preprocessor-level. This header depends on consumers knowing the corresponding register addresses from companion `*_offset.h` or similar generated headers. The constants themselves are independent and can be included anywhere C preprocessor macros are available.

Integration role: this file is ABI/binary-tooling relevant because these masks define exact hardware register layouts. Driver code that writes MMIO registers, configures performance counters, samples SPM rings, or decodes hardware state must use these masks consistently with the ASIC generation. Incorrect masks can silently program the wrong bits and affect profiling, scheduling diagnostics, cache behavior, or GPU stability.

Risks and caveats:

- The chunk starts mid-definition and ends truncated at `RLC_SPM_ACCUM_THRESHOL`, so this is only a partial view.
- Many fields are marked `RESERVED`; consumers should preserve reserved bits unless hardware documentation explicitly allows writes.
- Some high counter halves are not full 32-bit, for example `PA_SU_PERFCOUNTER*_HI` uses `0x0000FFFFL`; combining counters must respect per-register width.
- Similar registers differ subtly by block: selector width, field names, and `PERF_MODE` ordering are not uniform.
- Masks use `L` integer suffixes; code should avoid sign-extension or type-width surprises by using unsigned 32-bit operations where appropriate.

Study notes: treat this as a hardware register schema, not hand-written logic. The repeated pattern is register name, field `__SHIFT`, and field `_MASK`. To program a field, clear with the mask, shift the encoded value by `__SHIFT`, then apply the mask. To read a field, mask first and shift down. For perf work, first identify the block, then pair its `*_SELECT` register with the matching `*_PERFCOUNTER_LO/HI` registers and any global control such as `CP_PERFMON_CNTL` or `RLC_SPM_*`.

### Chunk 14: `chunk-56a244363d0a-00014-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

Partial header chunk defining AMD GC 10.1.0 register field shifts and masks. It is a hardware-facing C preprocessor interface: symbols follow `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, with no functions, structs, or runtime logic.

Visible content covers several register blocks:
- RLC SPM/perfmon controls: sampling thresholds, segment sizes, virtual pause/status, SPM memory/client control, interrupts, sample counts.
- Performance counter selectors for RLC, RMI, GCR, UTCL1, PA_PH, GL1A, CHA, GUS, GC_ATC_L2, GCMC_VM_L2, and GCVML2.
- `gc_rlcdec`: core RLC control/status, safe mode handshakes, timers, load balancing, clock/power gating, CGCG/CGLS, SRM command FIFOs, SMU messages/arguments, UTCL1 controls/errors, prewalker translation triggers, shader profiling, SPP, and CPAXI doorbell monitor fields.
- `gc_rlcrdec`: SPP CAM and PACE scratch register access fields.
- `gc_rlcsdec`: RLCS exception registers, clock-gating/deep-sleep controls, GPM status, IOV state, IH interrupt metadata, WGP status/change tracking, CP/SPM interrupt info, DSM trigger, fast clock status, and a truncated bootload status definition.

Integration role: this header is meant to pair with address/register-name headers and AMDGPU MMIO access helpers. Driver code can use these masks/shifts to compose register writes and decode register reads without hard-coding bit positions. Because these values describe GPU hardware ABI, correctness depends on matching the GC 10.1.0 register spec exactly.

Important patterns:
- Full-width payload registers use `*_MASK 0xFFFFFFFFL`.
- Packed counters often use repeated byte, nibble, or 10-bit fields, e.g. `*_PERF_SEL`, `*_PERF_SEL1`, `*_CNTR_MODE`, `*_PERF_MODE`.
- Control/status registers expose enable, reset, clear, busy, valid, interrupt, and reserved fields.
- Reserved masks are explicitly defined and should be respected when preserving unrelated bits.

Risks and study notes:
- The chunk starts and ends mid-file; the first visible token is incomplete and the final `RLC_RLCS_BOOTLOAD_STATUS__RESERVED_MASK` is truncated.
- Field spellings must be treated as API, even when odd: examples include `CGLS_REP_COMPANSAT_DELAY`, `DYMANIC_WGP_STATUS_CHANGED`, and mixed-case names like `StallOnTrans`.
- Many fields are write-sensitive hardware controls such as reset, clear, power-gating, clock-gating, and safe-mode commands; incorrect masks can hang or misconfigure the GPU.
- Do not infer field semantics beyond the names and masks here; this chunk only provides bit layout, not sequencing rules.

### Chunk 15: `chunk-56a244363d0a-00015-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 10.1.0. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` macros for hardware register fields. The visible portion covers the tail of `RLC_RLCS_*` definitions and a large `addressBlock: gc_pwrdec` section for clock/power-gating control registers.

Important symbol groups include `RLC_RLCS_POWER_BRAKE_CNTL`, `RLC_RLCS_CMP_IDLE_CNTL`, `RLC_RLCS_GRBM_IDLE_BUSY_STAT`, `RLC_RLCS_BOOTLOAD_ID_STATUS1/2`, and many `CGTS_*` power/clock-gating registers. `RLC_RLCS_BOOTLOAD_ID_STATUS1` maps IDs 0-31 to individual bits, while `RLC_RLCS_BOOTLOAD_ID_STATUS2` maps IDs 32-63 similarly. `CGTS_SA*_QUAD*_SM_CTRL_REG` fields define sequencing delays, override bits, clock-gating mode, software clock enable, and clock-enable delay. `CGTS_STATUS_REG` exposes per-shader-array/per-quad MGCG enable and clock-gating status fields.

The repeated `CGTS_SA{0,1}_WGP*_CU*_..._CTRL_REG` families describe per-shader-array, per-WGP, per-CU control fields for SIMD, SQ, SQC, LDS, TA/TD, and TCP subblocks. These share a common bit layout: low 4-bit block state fields, override bits, 2-bit busy override fields, load/store override bits, and `SIMDBUSY` override bits. Some CU0 SIMD0/SIMD1 definitions include extra `SQC` or `LDS` field groups at bits 20-28, while CU1 variants shown often contain only the SIMD/SQ or TA/TD/TCP field pairs.

Dependencies are purely textual C preprocessor usage. This header depends on consuming driver code knowing the corresponding register addresses from companion headers; this file provides masks and shifts only. Integration role is hardware ABI support: driver register programming code can compose, extract, or update bitfields consistently for GC 10.1.0 AMD GPU blocks without duplicating numeric constants.

Risks are typical for generated hardware headers. A wrong mask or shift silently programs the wrong hardware bit, which can affect firmware bootload status handling, power brake interrupts, idle detection, clock gating, or compute-unit power behavior. Several masks use the high bit, e.g. `0x80000000L`; consumers should use unsigned-width-safe operations where needed. Reserved fields are explicitly named in some registers, but writing reserved masks from generic update helpers would be unsafe unless the call site preserves register contents.

Study notes: treat this file as data, not logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For any register update, pair the mask with its matching shift from the same register-family macro. The chunk begins and ends mid-file, so surrounding include guards, register-address definitions, and later `CGTS_*` entries are not visible here.

### Chunk 16: `chunk-56a244363d0a-00016-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

Partial view of an AMD GC 10.1.0 register mask header. This chunk defines C preprocessor constants for bit shifts and masks used to access fields inside GPU graphics-core registers. It is data-only: no functions, structs, includes, or executable logic are visible.

Purpose: expose symbolic bitfield layouts for AMDGPU driver code that programs GC clock gating, shader/CU control, command processor microcode memory, instruction-cache base/control registers, and selected graphics indexing registers.

Important symbol groups visible:

- `CGTS_SA*_WGP12_CU*_..._CTRL_REG`: per-shader-array/per-WGP/per-CU control fields for `SIMD0`, `SIMD1`, `SQ0`, `SQ1`, `SQC`, `LDS`, `TA`, `TD`, `TCPF`, and `TCPI`. These define repeated `*_SHIFT` and `*_MASK` pairs for override, busy override, light-sleep override, and SIMD-busy override fields.
- `CGTT_*_CLK_CTRL`: many graphics clock-gating control registers, generally sharing `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, and register/core/perf override masks. Visible blocks include SPI, PC, BCI, VGT, IA, WD, GS_NGG, PA, SC, SQ, SX, TD, TA, TCPI/TCI/TCPF, GDS, DB, CB, GL2, CP, RLC, RMI, UTCL1, GCEA, CAC, GRBM, GL1, CH*, GUS, and PH clock controls.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`: force-WGP-on masks split by shader array, with `SA0` in low 16 bits and `SA1` in high 16 bits.
- `RLC_GFX_RM_CNTL`: resource-management validity bit plus reserved mask.
- `addressBlock: gc_hypdec`: begins another register block for CP/RLC-related low-level control.
- `CP_*_UCODE_ADDR`, `CP_*_UCODE_DATA`, `CP_ME_RAM_*`: command processor microcode and ME RAM address/data fields.
- `CP_*_IC_BASE_*`, `CP_*_IC_BASE_CNTL`, `CP_*_IC_OP_CNTL`: instruction-cache base address, VMID, execution-disable, cache-policy, invalidate, and prime fields for PFP, ME, CE, CPC, and MES.
- `CP_MES_*`: MES instruction/data/local base, mask, aperture, and bounds fields.
- `GFX_PIPE_PRIORITY`, `GRBM_GFX_INDEX_SR_SELECT`, `GRBM_GFX_INDEX_SR_DATA`: graphics pipe priority and graphics index selection/data fields; the chunk ends mid-definition at `GRBM_GFX_INDEX_SR_DATA__INSTANCE_BROADCAST_WRITES__SHIFT`.

Dependencies are implicit: consumers must pair these masks with the corresponding register address definitions, likely from adjacent generated AMD ASIC register headers. The constants use `L`-suffixed integer literals and conventional `FIELD__SHIFT` / `FIELD_MASK` naming expected by driver register access macros.

Integration role: this header is an ABI-adjacent hardware contract between the AMDGPU kernel driver and GC 10.1.0 silicon. Register programming code can compose and extract fields without hard-coding numeric bit positions. Because these definitions describe hardware-visible MMIO fields, incorrect values can affect clock gating, shader block control, command processor firmware loading, cache invalidation, and low-level GPU scheduling/memory behavior.

Risks and cautions:

- The chunk starts and ends mid-file, so surrounding include guards, register address definitions, and complete trailing fields are not visible.
- Many blocks are highly repetitive but not identical; copying a mask from a similar register can be wrong where fields are omitted, renamed, or shifted.
- Reserved, spare, and unused masks are present. Driver code should avoid writing arbitrary values into these fields unless the hardware programming guide explicitly requires it.
- Clock-gating override fields can change power/performance behavior and may expose hangs if programmed out of order.
- CP microcode and cache-control fields are especially sensitive because they affect firmware address/data paths and instruction-cache coherency.

Study notes: treat this as generated hardware metadata, not hand-authored logic. The useful reading pattern is to identify the register prefix, then compare each field’s `__SHIFT` with its mask width. Most `CGTT_*` controls use low nibble `ON_DELAY`, bits `4..11` for `OFF_HYSTERESIS`, mid bits for stall overrides, and high bits for soft/core/register overrides, but exceptions such as `PC`, `SC`, `GCEA`, `GUS`, `CP`, and `RLC` should be checked individually.

### Chunk 17: `chunk-56a244363d0a-00017-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

Partial view of an AMDGPU ASIC register bitfield mask header for GC 10.1.0. The visible content is entirely C preprocessor definitions mapping hardware register fields to `__SHIFT` and `__MASK` constants. These are ABI-adjacent MMIO definitions: driver code can compose, extract, or update hardware register fields without hard-coding bit positions.

Important symbol groups visible:

- `GRBM_*`: graphics register broadcast/indexing and CAM remap fields.
- `RLC_*`: RLC virtualization, timer, clock, firmware/ucode, interrupt, scratch, semaphore, reset-vector, and IOV state fields.
- `SDMA0_*` / `SDMA1_*`: hypervisor decode fields for SDMA engines, including ucode address/data, VM context, active function ID, VF enable/reset, and context register save masks.
- `GCMC_VM_FB_SIZE_OFFSET_VF0` through `VF31`: per-virtual-function framebuffer size/offset fields.
- `GCVM_*`: IOMMU, PCIe ATS, MARC enable/base/relocation/length controls.
- `GC_CAC_*` and `SE_CAC_*`: clock/activity counter configuration, weights, accumulators, overrides, stall/power-break pattern LUTs, and update status.
- `GLB_*_SAMPLEDELAY` and `SE_*_SAMPLEDELAY`: SPM sampling delay fields for global and shader-engine blocks.

Dependencies are implicit: consumers need corresponding register address definitions from companion ASIC headers, plus AMDGPU helper macros or idioms that apply `MASK` and `SHIFT`. This file supplies field layout only; it does not define register offsets, types, inline helpers, validation, or access policy.

Integration role is low-level hardware description for the AMD DRM driver. It likely feeds code that programs GC virtualization, RLC firmware state, SDMA context switching, VM/IOMMU behavior, power/CAC tuning, and performance sampling. Because these constants describe silicon-defined layouts, correctness depends on matching the exact ASIC generation and register block.

Risks and caveats:

- Bitfield mistakes are high impact: an incorrect mask or shift can write reserved bits, corrupt VM/IOV state, break firmware loading, or misconfigure power/performance controls.
- Many fields are repeated across numbered VFs, SDMA engines, accumulators, and sample-delay registers; copy/paste or generator drift is plausible.
- Several masks cover reserved regions. Callers should avoid writing reserved bits unless required by documented reset values.
- `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on C integer typing behavior; consumers should use unsigned register types to avoid sign-extension surprises.
- This chunk starts mid-definition and ends mid-line, so include guards, generation comments, license, and complete trailing register definitions are not visible here.

Study notes: read this file as generated register schema, not business logic. The naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives bit offset and `REGISTER__FIELD_MASK` gives the already-positioned bit mask. For programming a field, callers normally clear `FIELD_MASK`, shift the value by `FIELD__SHIFT`, then mask before OR-ing. For reverse engineering driver behavior, search for these macro names in GC/RLC/SDMA/VM code to see which hardware paths are actually exercised.

### Chunk 18: `chunk-56a244363d0a-00018-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 10.1.0 shader/graphics blocks. It defines `#define` constants for register field shifts and masks, with no executable logic, types, functions, or includes visible in this chunk.

Important visible symbol groups:

- `SE_SA*..._SAMPLEDELAY`: repeated sample delay fields for shader engine/shader array/WGP subblocks. Each visible register exposes `SAMPLEDELAY` at shift `0x0` with mask `0x0000003FL`, and `RESERVED` at shift `0x6` with mask `0xFFFFFFC0L`.
- `SQ_DEBUG_STS_GLOBAL*` and `SQ_DEBUG_STS_LOCAL`: shader queue debug status masks for busy flags, FIFO levels, interrupt-message busy state, wave levels, and local pipeline busy indicators.
- `SQ_WAVE_*`: wavefront state/debug register layouts, including mode/status/trap status, hardware IDs, GPR/LDS allocation, instruction-buffer status, PC, instruction word, TTMP registers, `M0`, `EXEC`, scratch, and XNACK mask fields.
- `SQ_INTERRUPT_WORD_*`: 64-bit-looking interrupt word encodings. Masks such as `0xC000000000L` and shifts up to `0x26` mean consumers must use sufficiently wide integer types.
- `DIDT_*`: dynamic power/throttling-related bitfields for `SQ`, `DB`, `TD`, and `TCP` blocks. These include control, power threshold, stall control, tuning, stall pattern, MPD scale factor, stall release, weights, EDC control/status/overflow, rolling power delta, PCC perf counter, throttle control, and stall event counters.

Dependencies are implicit: this header is meant to be included by AMDGPU driver code that reads, writes, or decodes GC register values. The constants pair with register address definitions from companion headers; this chunk only supplies field masks and shifts.

Integration role: it provides ABI/binary-tooling-relevant register layout constants used to construct MMIO register values and decode hardware status. Because names encode hardware blocks and fields, downstream code likely uses token concatenation or direct macro references.

Risks and caveats:

- The chunk begins mid-definition with a lone `0`, so the first visible line is incomplete context.
- Most masks use `L`; wide interrupt masks exceed 32 bits, so 32-bit assumptions would truncate them.
- Repetitive generated macros are easy to mistype in manual edits; changes should come from the register-generation source when possible.
- Reserved masks are exposed but should generally not be written as arbitrary values unless hardware documentation explicitly allows it.
- The visible `#endif` confirms this is the end of the header, but the guard name and earlier definitions are not visible.

Study notes: treat this file as hardware schema, not algorithmic code. The main thing to learn is the naming convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers typically extract a field as `(value & FIELD_MASK) >> FIELD__SHIFT`, and set fields by shifting into the masked region.
