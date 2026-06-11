# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Chunk count: 18

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00001-of-00018_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00002-of-00018_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00003-of-00018_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00004-of-00018_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00005-of-00018_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00006-of-00018_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00007-of-00018_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00008-of-00018_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00009-of-00018_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00010-of-00018_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00011-of-00018_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00012-of-00018_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00013-of-00018_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00014-of-00018_research.md` |
| 15 | 3670016-3932160 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00015-of-00018_research.md` |
| 16 | 3932160-4194304 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00016-of-00018_research.md` |
| 17 | 4194304-4456448 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00017-of-00018_research.md` |
| 18 | 4456448-4688779 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h/chunk-30d0d4447a54-00018-of-00018_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-30d0d4447a54-00001-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

**Purpose:** Partial generated-style AMD GPU register bitfield header for GC 12.1.0 SDMA0. It defines C preprocessor constants for register field shifts and masks, used by driver code to compose, extract, and validate MMIO register values without hard-coded bit positions.

**Important symbols/configuration:** The file is guarded by `_gc_12_1_0_SH_MASK_HEADER` and contains only `#define` constants. Visible coverage is primarily `SDMA0_*` registers for the `CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmadec` address block. Major groups include global SDMA control/status (`SDMA0_SDMA_CNTL`, `STATUS_REG`, `STATUS1_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`), microcode/version/power/cache/clock-gating controls, UTCL1/TLB/XNACK/page/invalidation fields, RAS/poison/IOV violation logging, queue reset/dequeue controls, and repeated per-queue register layouts for queues 0 through part of queue 6.

**Dependencies:** No includes and no executable code are visible. This header depends on consumers following the AMD register macro naming convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The constants are intended to pair with address-definition headers and register access helpers elsewhere, but those files are not visible in this chunk.

**Integration role:** This is ABI/binary-tooling-relevant hardware interface data. Kernel GPU code can use these masks for SDMA queue setup, ring buffer pointers, indirect buffers, doorbells, MQD base/control, AQL mode, preemption, context status, fault reporting, clock/power management, and diagnostics. The repeated queue blocks provide identical bit layouts across SDMA queues, making queue-indexed driver logic possible when combined with register address definitions.

**Risks:** Incorrect mask/shift values can cause silent hardware misprogramming, hangs, missed interrupts, bad VMID/VFID attribution, broken preemption, or invalid memory accesses. Reserved fields are exposed as masks in several registers; consumers must avoid writing non-reset values unless hardware documentation requires it. Many address fields start at shift `0x2` with masks ending in `...FFFCL`, implying alignment-sensitive programming. Queue blocks are repetitive, so copy/generated errors are plausible and hard to spot manually. The chunk ends mid-definition at `SDMA0_SDMA_QUEUE6_SCHEDULE`, so queue 6 and later content cannot be fully assessed here.

**Study notes:** Treat this file as a register contract, not logic. Key areas to study are `SDMA0_SDMA_CNTL` for feature/interrupt enables, `SDMA0_SDMA_STATUS*` for idle/fault diagnosis, `SDMA0_SDMA_UTCL1_*` for VM/TLB and XNACK behavior, and `SDMA0_SDMA_QUEUE*_RB_*` / `IB_*` / `DOORBELL*` for queue bring-up. When reading consuming code, check that values are shifted before masking consistently and that 64-bit addresses are split into LO/HI registers respecting the low-bit alignment masks.

### Chunk 2: `chunk-30d0d4447a54-00002-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 12.1.0 SDMA hardware. It defines `#define` constants for register field shifts and masks, not executable code. Consumers use these macros to pack, extract, or test MMIO register fields when programming or diagnosing SDMA engines.

Important visible symbol groups:

- `SDMA0_SDMA_QUEUE6_*` through `SDMA0_SDMA_QUEUE9_*`: queue register fields for ring buffer control, base pointers, read/write pointers, indirect buffer control, doorbells, context save area, scheduling, preemption, AQL control, mid-command state/data, utilization counters, MQD base/control, and context status.
- `SDMA0_SDMA_VM_CTX_*`, `SDMA0_SDMA_ACTIVE_FCN_ID`, `SDMA0_SDMA_VM_CTX_CNTL`, `SDMA0_SDMA_VIRT_RESET_REQ`: virtualization/VM context and function-id fields.
- `SDMA0_SDMA_CONTEXT_REG_TYPE{0,1,2}` and `SDMA0_SDMA_PUB_REG_TYPE{0,1,2,3}`: bitmaps classifying which queue/public registers belong to context or public register sets.
- `SDMA0_SDMA_PERFCNT_*` and `SDMA0_SDMA_PERFCOUNTER*`: performance counter selection, mode, enable/clear, result control, and counter value fields.
- `SDMA0_GFX_ICG_SDMA_CTRL`: SDMA clock-gating soft override and hysteresis fields.
- `SDMA1_SDMA_*`: beginning of the second SDMA engine’s equivalent register field set, including decoder start, microcode revision, power/control, status, cache, UTCL1/XNACK/invalidation, queue status/reset/dequeue, RAS/poison info, and the start of queue0 ring-buffer control.

Dependencies are implicit C preprocessor usage only. The chunk does not show includes, types, functions, or helper macros. These constants are likely paired with separate register offset headers and used by AMD DRM code that reads/writes hardware registers.

Integration role: this file is hardware ABI documentation encoded as C macros. Correctness depends on exact bit positions matching the GPU specification. The repeated queue layout lets driver code program multiple SDMA queues using queue-specific constants, while status/error masks support debugging, reset, virtualization, RAS, page fault, doorbell, and performance-counter paths.

Risks and sharp edges:

- The chunk starts and ends mid-file; the first visible line is a dangling `_CNTL__CONTEXT_QUANTUM__SHIFT`, and the final `SDMA1_SDMA_QUEUE0_RB_CNTL__RB_SIZE_MASK` is truncated.
- Reserved fields are still named and masked in places; driver writes should avoid unintentionally modifying reserved bits unless surrounding code explicitly preserves register values.
- Many masks encode address alignment, commonly `__SHIFT 0x2` with `0xFFFFFFFCL`; callers must shift/mask consistently or lose low address bits.
- Queue blocks are highly repetitive, so copy/paste or generator errors would be hard to spot manually.
- These macros are compile-time constants with `L` suffixes; code should use appropriately sized unsigned register types when combining high-bit masks such as `0x80000000L`.

Study notes: understand the naming convention as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For a field value, consumers typically clear with `~FIELD_MASK`, shift the value by `FIELD__SHIFT`, then mask. The SDMA queue model here centers on ring buffers, indirect buffers, doorbells, context switching, AQL packets, and per-queue status/error reporting.

### Chunk 3: `chunk-30d0d4447a54-00003-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated AMD GPU register bitfield header for `gc_12_1_0`, focused on `SDMA1` queue and SDMA virtualization/register-type masks. It defines C preprocessor constants for register field shifts and masks, not executable logic.

Important symbols are repeated per queue `SDMA1_SDMA_QUEUE0` through visible `QUEUE9`. Each queue block exposes the same register fields: ring buffer control/base/read/write pointers, indirect buffer control/base/size, doorbell state/log/offset, CSA address, scheduling, preemption, AQL control, mid-command state/data, utilization counters, wait threshold, MQD base/control, and context status. Key control fields include `RB_ENABLE`, `RB_SIZE`, `RB_VMID`, `IB_ENABLE`, `CMD_VMID`, `IB_PRIV`, `DOORBELL__ENABLE`, `AQL_ENABLE`, `MIDCMD_PREEMPT_ENABLE`, and exception/status masks such as `PAGE_EXCEPTION`, `QUEUE_HANG_EXCEPTION`, `DOORBELL_ERROR_EXCEPTION`, and `WPTR_LT_RPTR_EXCEPTION`.

The visible virtualization/hypervisor section begins at `addressBlock: CHIP_XCD_gfxip_xcc_gfx_cpwd_sdma_sdmahypdec:1`. It defines VM context address/control masks, active function ID fields, virtual reset request bits, and register-type bitmaps such as `SDMA1_SDMA_CONTEXT_REG_TYPE0`, `TYPE1`, `TYPE2`, and `SDMA1_SDMA_PUB_REG_TYPE0/1`. These bitmap registers classify which SDMA context or public registers are included in a type/category.

Dependencies are implicit: this header is meant to be included by AMD DRM kernel code alongside matching register-address headers. Callers use these `__SHIFT` and `_MASK` constants to compose or decode 32-bit MMIO register values. No functions, structs, includes, or compile-time guards are visible in this chunk.

Integration role: it is ABI/hardware-contract source for programming SDMA1 queues on this ASIC generation. Incorrect masks or shifts would directly corrupt hardware register programming, queue setup, context save/restore, doorbells, VMID assignment, or fault handling.

Risks and study notes:
- The chunk starts and ends mid-file; the leading `3EL` and trailing incomplete `SDMA1_SDMA_PUB_REG_TYPE1__SDMA_UTCL1_CNTL__SHIFT` are partial chunk artifacts.
- Address fields with `__SHIFT 0x2` and masks ending in `...FFFCL` imply 4-byte alignment; callers must preserve low reserved bits.
- Many queues share identical field layouts, so copy/generated consistency is central.
- Masks using high bits such as `0x80000000L` should be handled through unsigned/register helper paths to avoid signedness surprises.
- Reserved masks are present in type/public register maps; code should avoid writing reserved bits unless hardware documentation explicitly requires it.

### Chunk 4: `chunk-30d0d4447a54-00004-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 12.1.0. It defines `#define` constants for register field shifts and masks, mostly using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible slice covers SDMA1, GRBM, CP/CPC/CPF, VGT/GE, and compute shader dispatch/configuration registers.

Important symbol groups:
- `SDMA1_*`: SDMA public register type bitmaps, VM/MCU/icache controls, SDMA performance counter configuration/results, and SDMA clock-gating override controls.
- `GRBM_*`: graphics register bus manager status, reset, timeout, read/write error, interrupt, fence, scratch, power, IOV, and clock/control fields.
- `CP_*`, `CP_CPC_*`, `CP_CPF_*`: command processor debug/status/busy/stall fields, queue availability, ring/indirect buffer pointers, interrupt debug, privilege violation address capture, and GRBM credit/free-count fields.
- `VGT_*`, `GE_*`, `WD_UTCL1_*`, `IA_UTCL1_*`: graphics frontend/draw/tessellation/geometry/UTCL1 status and control masks.
- `COMPUTE_*`: compute dispatch initiator, grid dimensions, start/restart coordinates, program addresses, resource descriptors, VMID, limits, temporary ring sizing, CU enable masks, static thread management per SE, user data registers, relaunch payloads, and wave restore address fields.

There are no functions or runtime logic here. The file supplies ABI-sensitive constants consumed by AMDGPU driver code that programs or decodes memory-mapped hardware registers. Integration depends on exact macro names and bit layouts matching the corresponding GC 12.1.0 register address header and hardware specification. The address block comments, such as `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_grbmdec`, indicate hardware register-bank grouping, but this chunk only includes masks/shifts, not register addresses.

Dependencies are implicit C preprocessor use only. Consumers are expected to combine these constants with register read/write helpers elsewhere, typically by masking, shifting, setting, or decoding 32-bit register values. The `L` suffix on masks makes the constants long integer literals, matching common kernel register-header convention.

Risks:
- Bitfield constants are hardware-contract data; a single wrong shift or mask can cause bad register programming, broken reset/idling logic, invalid diagnostics, or GPU hangs.
- Several fields touch sensitive control paths: soft reset (`GRBM_SOFT_RESET`), clock gating overrides, privilege violation reporting, UTCL1 fault/retry/PRT status, compute resource limits, shader program resource descriptors, and SDMA MCU/cache controls.
- Reserved masks appear in multiple registers; driver code should avoid writing reserved bits unless existing hardware programming sequences require it.
- This chunk begins and ends mid-file, so include guards, address definitions, neighboring register families, and possible generation metadata are not visible.

Study notes:
- Treat this header as generated hardware metadata, not hand-authored algorithmic code.
- Pair each `*_MASK` with its matching `*_SHIFT`; masks are already positioned in the 32-bit register word.
- For compute dispatch, focus on `COMPUTE_DISPATCH_INITIATOR`, `COMPUTE_PGM_RSRC1/2/3`, `COMPUTE_RESOURCE_LIMITS`, `COMPUTE_TMPRING_SIZE`, and `COMPUTE_USER_DATA_0..31`.
- For GPU-idle/reset/debug paths, focus on `GRBM_STATUS*`, `GRBM_SOFT_RESET`, `CP_*_STATUS`, `CP_*_BUSY_STAT`, and `CP_*_STALLED_STAT*`.
- For virtualization/fault diagnostics, inspect `GRBM_IOV_ERROR_FIFO`, `GRBM_READ_ERROR*`, `GRBM_WRITE_ERROR`, `*_PRIV_VIOLATION_ADDR*`, and `IA_UTCL1_STATUS` / `WD_UTCL1_STATUS`.

### Chunk 5: `chunk-30d0d4447a54-00005-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 12.1.0. It defines only C preprocessor constants: each visible register field has a `__SHIFT` and `__MASK` macro used by low-level DRM/AMDGPU code to compose, update, and decode 32-bit hardware register values.

Important visible areas:

- Compute relaunch/preallocation registers: `COMPUTE_RELAUNCH2`, `COMPUTE_RELAUNCH2_STATE_PAYLOAD`, `COMPUTE_DISPATCH_TUNNEL`, `COMPUTE_PREALLOC_CR_DB_BUFFER_SIZE`.
- CAC/EDC/throttle block: `GC_CAC_CTRL_*`, aggregate counters, EDC thresholds/status/overflow, throttle controls, stall patterns for `EDC`, `PCC`, `PWRBRK`, and `DIDT`.
- CAC weighting registers: many `GC_CAC_WEIGHT_*` macros pack 16-bit signal weights into lower/upper halfwords.
- EA/CPWD SDP block: `GC_EA_CPWD_VC_MAP`, arbitration priorities, credit limits/reserves, request controls, error status, poison/parity error injection/logging, and SDP enable bits.
- GCR access block: `GCR_PIO_*` and `GCR_NHTOE_*` define control/data paths with ready/done/tag fields.
- Command processor block: many `CP_*`, `CPC_*`, `CPF_*`, `CPG_*` masks for interrupts, UTCL1 controls/errors, ring buffer base/control/read/write pointers, doorbells, VMID reset/preempt/status, suspend/resume, DDID, MQD/HQD queue state, and debug controls.

Dependencies are minimal in this chunk: there are no functions, includes, structs, or enums visible. The macros depend on matching register address definitions elsewhere; this file supplies the bit layout, not the register offsets.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use these constants with MMIO read/modify/write helpers to program queues, interrupts, memory translation behavior, power/throttle controls, and error handling for this GPU generation.

Risks and study notes:

- No type safety: callers must shift values correctly and mask before OR-ing into register words.
- Several fields use high-bit masks such as `0x80000000L`; consumers should use unsigned-width-safe operations.
- Some field names naturally produce awkward macros like `*_MASK_MASK` because the hardware field itself is named `MASK`.
- There are many near-duplicate aliases, such as `CP_RB0_*` vs `CP_RB_*`, `CP_INT_*` vs ring/pipe-specific versions, and repeated ME pipe interrupt layouts; choosing the wrong instance would silently target the wrong hardware path.
- Address alignment is encoded in shifts/masks, for example address-low fields commonly start at bit `0x2`, `0x6`, or `0xc`.
- Error injection/control bits are present for poison and parity paths; these should be treated carefully in production driver paths.

### Chunk 6: `chunk-30d0d4447a54-00006-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

Partial view of a large AMD GPU ASIC register field header. This chunk contains only `#define` constants for register bitfield shifts and masks, grouped by `// addressBlock:` comments for GFX/CP hardware blocks. There are no functions, structs, includes, or executable code visible.

Purpose: provide symbolic bit positions and masks for programming or decoding GC 12.1.0 command processor, HQD/MQD queue, DMA, doorbell, GCR, GE/VGT, scratch, performance counter, and MES registers. These macros are hardware ABI surface: driver code can compose register values using `*_SHIFT` and `*_MASK` instead of hard-coded bit constants.

Important symbol families visible:
- `CP_HQD_*`, `CP_GFX_HQD_*`, `CP_MQD_CONTROL`: hardware queue descriptor and MQD controls, queue state, priorities, PQ/IB/IQ/EOP bases, read/write pointers, dequeue, offload, AQL, context save, error, and persistent state fields.
- `CP_DMA_*`: CP DMA watchpoints, source/destination addresses, command/control fields, read tags, and PFP/ME DMA command buffers.
- `CP_RB_*`, `CP_UNMAPPED_*`, `CP_DB_*`: ring buffer, doorbell, unmapped queue hit tracking, and queue/doorbell control fields.
- `CP_ME_CNTL`, `CP_MEC_CNTL`, `CP_MES_CNTL`: control bits for invalidating instruction caches, pipe reset, halt, step, and active state.
- `GCR_*`: graphics cache request controls, target disable/status, command status, and spare/credit fields.
- `GRBM_*`, `GE_*`, `VGT_*`: graphics block indexing, primitive/index/draw/tessellation state, shader stage enablement, geometry engine controls, and indirect draw/index fields.
- `CP_EOP_*`, `CP_APPEND_*`, `SCRATCH_REG*`: end-of-pipe event/writeback, append/fence state, scratch registers, and atomic scratch operations.
- `RLC_GPM_PERF_COUNT_*`, `CP_VGT_*_COUNT_*`, `CP_PA_*`, `CP_SC_*`: performance/stat counter configuration and 64-bit low/high counter fields.

Dependencies are implicit: consumers must include this header alongside matching register address definitions and use compatible kernel/driver register access helpers. The visible chunk itself depends only on the C preprocessor.

Integration role: this is a low-level register definition layer for AMD DRM GPU support. It bridges generated ASIC metadata and driver implementation code that configures queues, DMA, synchronization, performance counters, cache behavior, and graphics pipeline state.

Risks:
- Bitfield definitions are unforgiving; an incorrect shift or mask can program the wrong hardware field.
- Logical grouping comments do not create namespaces. Repeated macro names such as `CP_MQD_CONTROL__...` appear in multiple visible address blocks; identical redefinitions may be tolerated, but divergent values would create build warnings or semantic bugs.
- Many fields encode address alignment by omitting low bits, e.g. shifts at `0x2`, `0x5`, `0xc`; consumers must pass properly aligned addresses.
- Reserved fields are defined with masks in several registers. Driver code should avoid writing nonzero reserved bits unless hardware documentation requires it.
- This chunk starts and ends mid-file, so include guards, generation comments, and adjacent register definitions are not visible.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Use mask width plus shift to infer field size. AddressBlock comments are useful for mapping registers to hardware decode regions, but not for C symbol scoping. For queue programming, focus on `CP_HQD_*`, `CP_MQD_CONTROL`, `CP_HQD_PQ_*`, `CP_HQD_IB_*`, and doorbell macros; for synchronization and writeback, focus on `CP_EOP_*`, `CP_APPEND_*`, and cache-policy/scope fields.

### Chunk 7: `chunk-30d0d4447a54-00007-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 12.1.0. It contains only C preprocessor `#define`s for register field shifts and masks; there are no functions, types, includes, or executable logic visible. The file is ABI/hardware-interface relevant because these constants describe exact bit layouts used when programming or decoding GPU MMIO/register values.

Important symbol groups visible:

- `CP_MES_*`: MES RS64/control processor fields for counters, timers, RISC-V-like machine CSRs, cache control, doorbells, process quantum timers, local aperture/base/mask registers, general-purpose registers, interrupts, metadata, and exception status.
- `CP_MEC_*`: MEC RS64 fields mirroring many MES concepts, including program counter start, trap vector, interrupt enable/pending state, cache invalidate controls, local memory aperture controls, perfcount controls, and exception status.
- `CP_GFX_RS64_*`, `CP_ME_RS64_*`, `CP_PFP_RS64_*`: graphics RS64 interrupt, cache, local aperture, GP register, instruction pointer, exception, and DC aperture definitions. The DC aperture set repeats across aperture indices `0..15` and instances `BASE0/MASK0/CNTL0` plus `BASE1/MASK1/CNTL1`.
- `CH_*` / `CHA_*` / `CHC_*`: channel arbiter/control/status masks, including burst controls, credits, free delays, FGCG overrides, buffer status, DCC error reporting, and DCC compression controls.
- `GLARB*` / `GLARBC*`: GL arbiter/control/status/performance fields, similarly covering burst behavior, credits, repeater clock-gating overrides, request/data credits, CREST mode, stalls, DCC errors, and DCC control.
- Perf counter data/select groups: `CPG_*`, `CPC_*`, `CPF_*`, `GRBM_*`, `GE1_*`, `GE2_DIST_*`, `GC_EA_CPWD_*`, `CHC_*`, `GLARBA_*`, `GLARBC_*`, `RLC_*`, `GCR_*`, `CHA_*`. These provide low/high counter value masks and event selection/control masks.
- `RLC_SPM_*`: streaming performance monitor ring/control fields, mux select address/data registers, segment sizing, accumulator RAM access, and accumulator status fields. The chunk ends mid-definition at `RLC_SPM_ACCUM_STATUS__FSMIsIdle__SHIFT`, so this source view is incomplete.

Dependencies are preprocessor-level only: consumers must include this header and use the `*_SHIFT`/`*_MASK` constants when composing or extracting register fields. The visible chunk does not show address definitions, helper macros, or include guards, so this file likely depends on surrounding generated headers or consumers for actual register addresses and read/write helpers, but those are not visible here.

Integration role: this header is a low-level contract between AMDGPU driver code and GC 12.1.0 hardware register layout. Higher-level driver code can use these constants for register programming, diagnostics, perf counter setup, cache/TLB/cache-control operations, interrupt handling, doorbell configuration, and debug/status decode without hardcoding bit positions.

Risks and maintenance notes:

- A wrong mask or shift silently corrupts hardware programming; changes should be treated as hardware ABI changes.
- Several fields are repeated mechanically across units and indices, so copy-generation consistency matters.
- Field names include apparent preserved hardware spelling such as `INSTRUTCION`; consumers may rely on that exact macro name.
- Masks use `L` suffix constants, so callers should be careful with signedness and promotion when combining into wider values.
- This chunk begins and ends in the middle of the file; do not assume complete register coverage from this excerpt alone.

Study notes: read each register as paired `FIELD__SHIFT` and `FIELD_MASK` definitions. Full-width fields commonly use shift `0x0` and mask `0xFFFFFFFFL`; packed control registers expose multiple smaller masks. The repeating aperture/perf-counter patterns are useful landmarks for understanding how AMDGPU code configures per-engine counters and RS64 local/data-cache address windows.

### Chunk 8: `chunk-30d0d4447a54-00008-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 12.1.0. It contains only preprocessor constants: each register field has a `__SHIFT` and `__MASK` macro used by driver code to compose, extract, and validate 32-bit MMIO register values. The chunk begins mid-definition and ends mid-definition, so it is only a partial view.

Important visible register groups include:

- RLC SPM/performance monitoring: `RLC_SPM_ACCUM_*`, `RLC_SPM_STATUS`, `RLC_PERFMON_CNTL`, `RLC_PERFCOUNTER*_SELECT`, `GCR_PERFCOUNTER*`, `CHA_PERFCOUNTER*`.
- GPU IOV/SR-IOV virtualization and scheduling: `RLC_GPU_IOV_*`, VF enable/mask/doorbell/status registers, active function IDs, scheduler block/config/status registers, SDMA status and busy status.
- RLC firmware/microcode access: `RLC_GPM_UCODE_*`, `RLC_LX6_*`, `RLC_SRM_*`, `CP_HYP_*_UCODE_*`, `CP_*_UCODE_*`, checksum/version fields, instruction/data cache base/control registers.
- Command processor hypervisor decode registers: `CP_HYP_CONTEXT_RANGE_*`, PFP/ME/MEC/MES/CPC instruction/data cache and memory-bound registers.
- GRBM targeting/remapping: `GRBM_GFX_INDEX_SR_*`, `GRBM_GFX_CNTL_SR_*`, `GRBM_SE_REMAP_CNTL`, `GRBM_SA_REMAP_CNTL`.
- RLC control, status, power, clock, timer, interrupt, and doorbell registers: `RLC_CNTL`, `RLC_STAT`, `RLC_PG_CNTL`, `RLC_CLK_*`, `RLC_GPM_TIMER_*`, `RLC_GFX_IH_*`, `RLC_RLCG_DOORBELL_*`, `RLC_RLCV_DOORBELL_*`.
- UTCL1 fault/status/control registers for RLC sub-blocks: `RLC_GPM_UTCL1_*`, `RLC_SPM_UTCL1_*`, `RLC_SRM_UTCL1_*`, `RLC_LX6_UTCL1_*`, `RLC_DMA_UTCL1_*`.
- Shader/power profiling controls: `RLC_SPP_*`, including shader profile enable, SSF capture thresholds, profile info, status, reset, and PVT counters.
- Memory/channel steering and disable masks: `GLARB_*`, `CH_*`, `GC_USER_*`.

Dependencies are implicit: this header depends on C preprocessor inclusion by AMDGPU driver code and on companion address/register-definition headers that provide the actual register offsets. The macros here do not define functions, types, storage, or register addresses. They are ABI/binary-tooling relevant because their numeric constants must exactly match hardware bit layouts.

Integration role: driver code can use these constants with register read/write helpers to set fields such as `RLC_PG_CNTL__GFX_POWER_GATING_ENABLE_MASK`, extract status such as `RLC_STAT__RLC_BUSY_MASK`, or program firmware/microcode windows using `*_UCODE_ADDR` and `*_UCODE_DATA` fields. The repeated `*_LO`/`*_HI` and `*_BASE_*` definitions show common 64-bit-address programming split across 32-bit registers.

Risks and caveats:

- Several visible masks cover reserved bits, for example `RLC_CNTL__RESERVED_MASK` and many `RESERVED_*` fields. Driver writes must preserve or intentionally program reserved bits according to hardware guidance.
- Some fields are multi-bit masks whose name may look boolean, such as `RLC_SPM_ACCUM_CTRL__StrobeStartSpm_MASK` being `0x000000F0L` while its shift is `0x4`; callers must not assume every strobe/control macro is single-bit.
- The file uses `L`-suffixed constants. In kernel C this is typical, but care is needed in expressions involving sign extension or wider integer promotion for masks like `0x80000000L` and `0xF0000000L`.
- This chunk is generated register data; manual edits are high risk because a one-bit mismatch can break hardware programming, virtualization isolation, firmware loading, power management, or fault handling.
- The final line is truncated at `RLC_GFX_IH_CLIENT_SE_STAT_H__SE6_BUFFER_LEVEL_MASK`, so the chunk does not include the complete definition set for that register.

Study notes: treat this as a hardware contract, not algorithmic code. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the right-shift amount and `REGISTER__FIELD_MASK` gives the unshifted bit mask. Useful clusters to study together are RLC power/clock gating, RLC firmware memory windows, GPU IOV scheduling/doorbells, CP firmware/cache controls, and UTCL1 error reporting.

### Chunk 9: `chunk-30d0d4447a54-00009-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 12.1.0. It defines `#define` constants for register field shifts and masks, mostly under RLC, RLCS, power/clock-gating, security/PSP, CP debug, and GFX IMU address blocks. The file is not executable logic; it is ABI-adjacent hardware interface data used by driver code to construct, decode, and test MMIO register values.

Important symbol patterns are consistent: each register field has `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Examples include interrupt-buffer status fields such as `RLC_GFX_IH_CLIENT_SDMA_STAT__SDMA*_BUFFER_LEVEL_MASK`, RLC microcontroller controls such as `RLC_LX6_CNTL__BRESET_MASK`, safe-mode handshakes such as `RLC_SAFE_MODE__CMD_MASK`, deep-sleep and clock-gating controls such as `RLC_RLCS_GFX_DS_CNTL__GFX_CLK_DS_ALLOW_MASK`, and IMU mailbox/status registers such as `GFX_IMU_RLC_MSG_STATUS__RLC2IMU_DONETOG_MASK`. Many whole-register fields use `0xFFFFFFFFL`, indicating pass-through data/status payload registers.

Dependencies are implicit: consumers need matching register address definitions from companion headers, plus AMDGPU helper macros/functions that apply masks and shifts when reading or writing MMIO. This chunk only supplies field layout constants, not register offsets, enum values, or semantic meanings beyond field names.

Integration role is low-level and broad. Visible address blocks include `rlcsdec`, `pfvfdec_rlc`, `pwrdec`, `pspdec`, `cp_pspdec`, `ch_pwrdec`, and `gfx_imudec`, suggesting this header supports RLC firmware control, SPM/performance sampling, interrupt handshakes, SDMA/CP coordination, power management, security/firewall ranges, virtualization, and IMU mailbox communication. Driver code can use these masks to preserve reserved bits, poll status bits, acknowledge interrupts, configure clock-gating, and exchange firmware messages.

Key risks are hardware-facing correctness risks. A wrong mask or shift can write reserved bits, clear the wrong interrupt, misread busy/idle state, break firmware handshakes, or corrupt power/security configuration. Several names include repeated `MASK_MASK` suffixes, lowercase `CMP_power_status`, and `TBD*` fields; these appear source-generated, so downstream code should avoid “cleaning up” names manually unless all users are updated. The chunk also starts and ends mid-file, so include guards, provenance comments, and adjacent definitions are not visible.

Study notes: read this file together with the matching register-offset header for `gc_12_1_0`. Track register groups by address-block comments. For usage searches, look for the full register prefix, not only field names, because constants are very repetitive. Treat reserved masks as important documentation for safe read-modify-write operations.

### Chunk 10: `chunk-30d0d4447a54-00010-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is an autogenerated-style register bitfield header for GC 12.1.0 AMD GPU hardware. It contains only preprocessor constants, chiefly `__SHIFT` and `__MASK` macros, used to pack/unpack MMIO register fields for several graphics IP blocks. There is no executable logic here; its value is as a hardware programming contract.

Purpose and structure:
- The dominant pattern is `REG__FIELD__SHIFT` plus `REG__FIELD_MASK`, giving exact bit positions for register fields.
- `// addressBlock:` comments segment the file by hardware sub-block, which is the main navigational aid in this otherwise flat macro list.
- This chunk covers several blocks:
  - `GFX_IMU_*`: IMU scratch registers, timestamps/offsets, interrupt controller, clock/reset/isolation, fence/debug/timer/RAM access, bootloader and instruction/data RAM access.
  - `GRBMH_*`: graphics register bus manager hub control/status, soft reset, read-error reporting, fine-grain clock gating knobs.
  - `GE_*` / `PA_*`: geometry engine, primitive assembly, clipping/scissor/rate-control, debug/status registers.
  - `SQ_*`, `SQC_*`, `SQG_*`, `SP_*`: shader queue/cache/global controls, timeouts, watches, UTCL0 controls, PIT/perf throttling, wave/debug controls.
  - `SX_DEBUG_*`: shader export / color-buffer pipeline debug-busy visibility, with dense per-bank/per-buffer occupancy bits.

Important symbols/configuration:
- Many registers are simple full-width payloads, e.g. `*_DATA_MASK 0xFFFFFFFFL`, scratch RAM, timer compare, RAM data, program counter.
- Split high/low register pairs are common and matter for tooling:
  - `GFX_IMU_FW_GTS_LO/HI`, `GFX_IMU_GTS_OFFSET_LO/HI`, `SQ_SHADER_CYCLES_LO/HI`, watch address high/low registers.
- Interrupt programming is heavily represented:
  - `GFX_IMU_PIC_INT_MASK`, `..._LVL`, `..._EDGE`, `..._PRI_0..7`, `..._STATUS`.
  - These are pure bitmaps/priority lanes and likely feed interrupt setup code elsewhere.
- Virtualization / VM routing fields appear in:
  - `GFX_IMU_IH_CTRL_2/3` (`VM_ID`, `VF_ID`, `VF`)
  - `SQ_CMD`, `SQ_WATCH*_CNTL`, `SQG_UTCL0_*`, `SQC_UTCL0_*`
- Power/reset/clock-gating control is a recurring theme:
  - `GFX_IMU_CLK_CTRL`, `..._GFX_RESET_CTRL`, `..._VDCI_RESET_CTRL`, `..._GFX_ISO_CTRL`
  - `GRBMH_FGCG*`, `SQC_MISC_CONFIG`, `SP_CONFIG`
- Debug-heavy blocks expose internal pipeline state rather than normal runtime knobs:
  - `SX_DEBUG_BUSY_*`, `PA_*_DEBUG_CNTL`, `SQ_DSM_CNTL*`, `SQ_TIMEOUT_STATUS_*`

Dependencies and integration role:
- This header depends on external consumers for meaning: register offset headers, MMIO read/write helpers, and ASIC-specific driver code that applies these masks.
- It is version- and block-specific (`gc_12_1_0`), so integration is likely via per-ASIC dispatch tables or conditional includes in the AMD DRM driver.
- Because these constants define exact bit layouts, they are ABI-like with respect to the hardware interface: changing them would break register programming, firmware interaction, debug tooling, and low-level reset/power flows.

Risks and caveats visible in the chunk:
- This is easy to misuse because many fields are dense single-bit maps or split multi-register values; callers must shift/mask correctly and preserve reserved bits.
- Similar-looking duplicated control families (`SQG_UTCL0_*` vs `SQC_UTCL0_*`, timer0 vs timer1, watch0..3) increase copy/paste risk in driver code.
- Debug and reset registers are especially dangerous: fields like `SOFT_RESET`, `CRESET`, `DRESET`, isolation, and clock-gating overrides can alter hardware state globally.
- The chunk is partial at both ends:
  - it starts midstream,
  - it ends with a truncated macro name in `SX_DEBUG_BUSY_9`,
  so this view is not sufficient for exhaustive symbol inventory.

Study notes:
- Read this file by address block, not linearly.
- Treat `*_STATUS`, `*_CNTL`, `*_DEBUG_*`, `*_RESET_*`, and `*_UTCL0_*` families as the most semantically important clusters.
- For reverse-mapping driver behavior, search for consumers of a specific register prefix first, then use this header to decode field composition.

### Chunk 11: `chunk-30d0d4447a54-00011-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

Partial view of an AMD GPU register bitfield header for `gc_12_1_0`. The chunk consists entirely of C preprocessor constants defining `__SHIFT` and `__MASK` values for hardware register fields. These are used by driver code to compose, extract, and test 32-bit register values without hard-coding bit positions.

Important visible register groups:

- `SX_DEBUG_BUSY_*`, `SPI_DEBUG_BUSY*`, `SPI_SLAVE_DEBUG_BUSY`: busy/status bit definitions for shader export and shader processor internal units.
- `SPI_*`: shader processor interface controls, debug registers, lifetime counters, CU masks, work-pending masks, trap-screen address fields, crawler configuration, export/scoreboard sizing, and shader wave accounting.
- `TD_*` and `TA_*`: texture data/address block controls, debug/status bits, anisotropic/determinism knobs, scratch registers, and power/debug controls.
- `DB_*`: depth buffer debug, FIFO depth, cache/free-line counters, watermarks, compression/memory arbitration, exception controls, clock-gating overrides, and summarizer timeouts.
- `CB_*`: color buffer hardware controls, cache eviction points, memory arbiter controls, and fine-grain clock-gating SRAM override masks.
- `RMI_*`: render backend memory interface controls/status, UTCL1-related behavior, crossbar arbitration, scoreboard flush/invalidation status, formatter limits, GLX client-ID maps, and spare/repair controls.
- `UTCL1_*`: L1 translation cache controls, hashing, allocation logging, and status.
- `SPI_SHADER_*`: shader program base addresses, resource registers, checksums, user data registers, request controls, GS/HS/PS configuration, meshlet dimensions/allocation, and shader accumulator fields.

Dependencies are implicit rather than included here: users need corresponding register address definitions, plus helper macros/functions elsewhere that shift/mask values when programming MMIO or command packets. This file provides field metadata only; it has no functions, types, includes, or runtime logic in the visible chunk.

Integration role is ABI/binary-tooling relevant because these constants encode the hardware register layout. Driver initialization, command submission setup, debugging paths, power/performance tuning, and GPU bring-up code can rely on these exact masks to program ASIC-specific registers. Any mismatch between mask/shift values and silicon documentation would produce incorrect register writes or incorrect decoding of status bits.

Risks and caveats:

- The chunk starts mid-definition, so the first visible line is incomplete context.
- Many fields are debug, spare, reserved, or disable/override bits; accidental use can alter hardware scheduling, clock gating, compression, memory ordering, cache behavior, or fault handling.
- Several similarly named registers differ by shader stage or block, e.g. `SPI_SHADER_PGM_RSRC*_PS`, `_GS`, `_HS`; copying values between stages would be unsafe.
- Reserved masks are explicitly defined in some registers, but the visible file does not say whether software may write them. Treat them as decode aids unless surrounding code documents otherwise.
- Address block comments partition definitions by hardware block, but this chunk does not include actual register addresses.

Study notes: read this as generated hardware metadata. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the least-significant bit, and `REGISTER__FIELD_MASK` gives the already-positioned mask. For multi-bit fields, callers usually clear `MASK`, shift a value by `SHIFT`, then mask it before OR-ing into the register value. For status/debug reads, callers mask then shift down to decode field values.

### Chunk 12: `chunk-30d0d4447a54-00012-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 12.1.0. It contains only C preprocessor `#define` constants: per-register field shift values and bit masks used to construct or decode 32-bit hardware register values.

Visible register groups include:

- HS/LS shader interface: `SPI_SHADER_PGM_RSRC1_HS`, `SPI_SHADER_PGM_RSRC2_HS`, `SPI_SHADER_USER_DATA_HS_0` through `_31`, `SPI_SHADER_REQ_CTRL_LSHS`, and `SPI_SHADER_USER_ACCUM_LSHS_*`.
- SPI scheduling/debug/control: `SPI_ARB_PRIORITY`, `SPI_ARB_CYCLES_*`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_GDBG_PER_VMID_CNTL`, `SPI_COMPUTE_QUEUE_RESET`, `SPI_COMPUTE_WF_CTX_SAVE`, DIDT throttling controls.
- TCP watchpoints: `TCP_WATCH0..3_ADDR_H/L` and `TCP_WATCH0..3_CNTL`, with split address fields, VMID, mode, and valid bits.
- Depth/stencil/render backend state: `DB_RENDER_CONTROL`, `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE*`, `DB_Z_INFO`, `DB_STENCIL_INFO`, depth/stencil base addresses, `DB_SHADER_CONTROL`, `DB_DEPTH_CONTROL`, `DB_STENCIL_CONTROL`, `DB_EQAA`, alpha-to-mask and stencil ref/mask registers.
- Rasterizer/scissor/viewport state: `PA_SC_VPORT_*`, `PA_SC_SCREEN_SCISSOR_*`, `PA_SC_WINDOW_*`, clip rects, edge rules, raster config, VRS controls and bases.
- Pixel shader input/export setup: `SPI_PS_IN_CONTROL`, `SPI_INTERP_CONTROL_0`, shader export format registers, `SPI_BARYC_CNTL`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, and `SPI_PS_INPUT_CNTL_0` onward. The chunk ends mid-definition for `SPI_PS_INPUT_CNTL_23`.

Dependencies are implicit: this header depends on consumers using the exact macro naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. No functions, types, includes, or runtime logic are visible in this chunk. It likely pairs with a register address header elsewhere, but that is not shown here.

Its integration role is hardware programming support for AMD DRM/amdgpu code: driver code can combine these masks and shifts to write MMIO/register packet fields without hard-coded literals. These constants are ABI/binary-tooling-relevant because they define the bit layout expected by the GPU hardware; even a one-bit error changes emitted register values.

Main risks are data accuracy and mechanical consistency. Reserved fields are explicitly named in several registers, so consumers must avoid treating them as stable feature bits unless hardware documentation requires it. Address fields such as `*_BASE_256B`, `*_BASE_HI`, and `TCP_WATCH*_ADDR_L` encode alignment or split-address assumptions. The `L` suffix on masks means these are long constants, so consumers should still prefer fixed-width unsigned operations when composing 32-bit register values.

Study notes: read this file as a hardware schema, not as executable logic. The most useful pattern is to group registers by block comments such as `spipdec`, `tcpdec`, and `gfxdec0`, then study each register’s fields by mask width and shift. Repeated numbered families, especially viewports and `SPI_PS_INPUT_CNTL_*`, are structurally uniform but not always identical: for example, visible `SPI_PS_INPUT_CNTL_20+` omit some point-sprite fields present in earlier entries.

### Chunk 13: `chunk-30d0d4447a54-00013-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated AMD GPU register bitfield mask header for GC 12.1.0 shader/graphics hardware. It contains only C preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks for programming packed 32-bit MMIO/register values. There are no functions, structs, includes, or executable logic visible.

Important symbols are grouped by register comment headers. The visible range starts mid-definition around `SPI_PS_INPUT_CNTL_23` and continues through many rasterization, shader input, blending, color-buffer, depth/stencil, binning, VRS, NGG, and PA/SC enhancement registers. Repeated indexed register families include `SPI_PS_INPUT_CNTL_24` through `_31`, `SX_MRT0_BLEND_OPT` through `_7`, `CB_BLEND0_CONTROL` through `_7`, `CB_COLOR0_*` through `CB_COLOR7_*`, `CB_MEM0_INFO` through `_7`, and multisample location groups like `PA_SC_AA_SAMPLE_LOCS_PIXEL_X0Y0_*`.

The constants encode low-level ABI between the AMDGPU driver and hardware: driver code can construct values by shifting field values by `__SHIFT` and masking with `__MASK`. Examples include color target configuration (`CB_COLORn_BASE`, `CB_COLORn_INFO`, `CB_TARGET_MASK`, `CB_SHADER_MASK`), blend state (`CB_BLENDn_CONTROL`, `SX_BLEND_OPT_*`), clipping/raster state (`PA_CL_*`, `PA_SU_*`, `PA_SC_*`), hierarchical Z/stencil surfaces (`PA_SC_HIZ_*`, `PA_SC_HIS_*`, `DB_HTILE_SURFACE`), and variable-rate shading controls (`PA_CL_VRS_CNTL`, `PA_SC_VRS_SURFACE_CNTL`).

Dependencies are implicit rather than textual. This header depends on consumers knowing the matching register addresses from companion register headers and using these names consistently with AMDGPU packet/MMIO write helpers. The `L` suffix on masks makes them C integer constants, but users still need suitable unsigned types when composing high-bit masks such as `0x80000000L` and `0xF0000000L`.

Risks are mostly data-integrity risks. A single wrong shift or mask silently programs the wrong hardware bits, which can break rendering, memory layout, compression, MSAA, binning, or synchronization behavior. The repeated indexed blocks are easy to mechanically copy with subtle mistakes. Some fields are marked `RESERVED_*` or `RSVD`; consumers should avoid treating those as stable feature controls unless the surrounding driver code explicitly requires them. This chunk is partial: it begins after a truncated line and ends at an incomplete `#define PA_SC_ENHANCE_2`, so the file cannot be assessed as syntactically complete from this view alone.

Study notes: read this as register documentation, not normal hand-written code. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; masks show field width and position, while shifts show where to place decoded values. Indexed families generally share identical field layouts across render targets or samples, which is useful for loops or table-driven state emission in consumers, but the header itself provides no helper abstraction or validation.

### Chunk 14: `chunk-30d0d4447a54-00014-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 12.1.0 shader/graphics blocks. It defines `#define` constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There is no executable logic in this view; its purpose is ABI/binary-tooling-relevant register packing/unpacking for kernel driver code that programs AMD GPU MMIO/register state.

Important visible register groups:

- `PA_SC_*`, `PA_PH_*`: scan converter / primitive handling controls, including binning overrides, event controls, FIFO sizing, VRS surface controls, HiZ/HiS debug and surface controls, trap-screen controls, and memory scope fields.
- `SQ_*`, `SH_MEM_*`: shader queue/runtime/debug and shader memory configuration fields, including trap base/memory addresses, indirect user indexing, user commands, wave status, and shader memory base/configuration.
- `SPI_*`, `PC_*`: shader processor input/debug/resource throttling/configuration, wave stall/trap controls, shader resource limits, compute context-save status, primitive/control FIFO tuning, launch guarantee controls, and SPI/TCP interaction.
- `UTCL1_*`, `TCP_UTCL0_*`: translation/cache control fields for UTCL1/UTCL0, identity modes, invalidation, fault/retry/thrashing behavior, VMID controls, permissions, and fragment sizing.
- `TCP_*`, `TXA_*`, `LDS_*`, `VC_*`: texture cache/status/control/compression/hash configuration, TX aligner controls, LDS config, credit/congestion controls, and cache invalidation/status bits.
- `VGT_*`, `GE_*`, `DB_*`, `SQC_*`, `TA_*`: tessellation/geometry rings, screen extents, line stipple state, thread trace userdata, SQC cache invalidation, texture base address, and occlusion counter fields.

Dependencies are implicit: consumers need the matching register address header and common AMDGPU bitfield helpers/macros that apply these masks and shifts. This file only provides field metadata; it does not show register addresses, enum values, reset defaults, validation rules, or helper functions.

Integration role: driver code can combine these constants with read-modify-write helpers to program hardware registers without hard-coded numeric bit positions. The `addressBlock:` comments partition fields by hardware decode block, which helps map register names to GPU subunits such as `sqdec`, `spidec`, `utcl1dec`, `tcpdec`, `gfxudec`, and `comp_wgsdec`.

Risks and maintenance notes:

- Constants are hardware-contract data. A wrong mask/shift can silently corrupt unrelated register fields.
- Many fields are debug, clock-gating, cache, VM, retry, reset, and resource-limit controls; misuse may cause hangs, performance regressions, bad memory behavior, or invalid synchronization.
- Some masks cover multi-bit fields while names look boolean, e.g. `*_ENABLE_PH_INTF_CLKEN_STRETCH_MASK`, `*_PERF_EN_OVERRIDE_MASK`, and many threshold/count fields.
- Repeated patterned blocks such as `UTCL1_IDENTITY_MODE0..7`, `SPI_RESOURCE_RESERVE_CU_0..15`, and `SPI_RESOURCE_RESERVE_EN_CU_0..15` are easy places for generator or copy/paste drift.
- The chunk starts and ends mid-file, so include guards, includes, adjacent register definitions, and full `WGS_COMPUTE_DISPATCH_INITIATOR` content are not visible here.

Study notes: treat this as generated hardware metadata, not hand-authored driver policy. When reading users of these symbols, check whether code masks input values before shifting, preserves reserved bits during writes, and distinguishes privileged-only/debug registers from normal runtime programming paths.

### Chunk 15: `chunk-30d0d4447a54-00015-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 12.1.0 shader/graphics blocks. It defines `#define` constants for register field shifts and masks, using the repeated convention:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible portion starts mid-record with WGS compute dispatch fields, then covers several address blocks: `wgsdec`, `gl1dec`, `pfonly_secacdec`, `perfddec`, and part of `perfsdec`.

Important symbol groups:

- `WGS_COMPUTE_*`: compute dispatch setup and state, including dimensions, start/restart coordinates, thread counts, program addresses, scratch addresses, shader resources, VMID, CU destination masks, static thread management per shader engine, user SGPR data, dispatch tunnel/relaunch, wave restore, and dispatch metadata.
- `WGS_*`: WGS/MEC/MES micro-engine controls and diagnostics: ucode address/data/checksum, suspend/resume state save, DDID, RS64 program counter/control/interrupt/cache registers, local aperture/base/mask, busy/stall status, latency stats, scratch index/data, metadata, IQ timers.
- `GL1*` / `GL1X*` / `GL1C*` / `GL1XC*`: GL1 arbitration, burst control, fine-grain clock-gating overrides, credits, compression controls, cache controller status, UTCL0 translation/cache behavior, fault/retry status, and inflight limits.
- `SE_CAC_*` and `DIDT_EDC_*`: shader-engine current/activity counting and dynamic power/throttle control fields, including CAC windows, override values, weight tables for units such as LDS, TCP, SQ, SP, SQC, CU, UTCL1, GL1C, SPI, plus EDC thresholds, stall patterns, status, overflow, and power delta counters.
- `*_PERFCOUNTER*_LO/HI`: raw low/high 32-bit performance counter data registers for GE2, GRBMH, PA, SPI, PC, SQ, SQG, SX, TA, TD, TCP, GL1, CB, DB, RMI, UTCL1, and WGS.
- `*_PERFCOUNTER*_SELECT`: selector/configuration fields for performance counters, including event selections, counter modes, performance modes, and user-defined busy masks.

Dependencies are implicit C preprocessor consumers in AMDGPU kernel driver code. This header contains no functions, types, includes, or runtime logic; it is intended to be paired with register address headers and helper macros that compose register values from masks/shifts.

Integration role: this file provides ABI-sensitive hardware register definitions for GC 12.1.0. Driver code can use these constants to program command processor/WGS state, configure GL1/UTCL behavior, control power/throttle mechanisms, and read or configure performance counters without hard-coding bit positions inline.

Risks:

- The chunk begins in the middle of a macro line, so this is not a complete file view.
- These constants are hardware-contract values; incorrect masks or shifts can corrupt register programming, hang GPU engines, break power management, or produce invalid performance counter readings.
- Many masks expose reserved or debug/control fields (`RSRV*`, `CHICKEN_BITS`, clock-gating overrides, halt/step controls). Accidental writes to these fields are high risk.
- Several address fields are shifted/aligned, e.g. base address low fields starting at bit `0xc`, `0x10`, `0x6`, or `0x2`; callers must supply appropriately aligned physical/GPU addresses.
- Some status fields pack multi-bit counters or enums, not booleans, such as `GL1C_STATUS__NUM_REQ_PENDING_FROM_L2_MASK`, `WGS_STATUS__GL1_XNACK_MASK`, and EDC throttle fields.

Study notes:

- Treat this as generated register metadata, not hand-written logic.
- Read masks together with shifts; a field value normally needs `(value << SHIFT) & MASK`.
- The address-block comments are useful boundaries for understanding hardware ownership: WGS command/scheduler, GL1 cache/frontend, SE power/throttle, performance counter data, and performance counter selectors.
- For compiler or binary-tooling study, this file is relevant as low-level target hardware interface data: it names shader dispatch resource fields, thread dimensions, program addresses, SGPR/VGPR resource encodings, and performance/debug observability registers.

### Chunk 16: `chunk-30d0d4447a54-00016-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GFX/GC 12.1.0 shader/graphics blocks. It contains only C preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks for programming or decoding hardware registers. The chunk begins mid-definition (`ERF_MODE2_MASK`), so the file context and include guards are not visible here.

Important symbol families visible:

- Performance counter selector fields for many graphics pipeline blocks: `PA_SU`, `PA_SC`, `SPI`, `PC`, `SQ`, `SQG`, `SX`, `TA`, `TD`, `TCP`, `GL1C`, `GL1XC`, `GL1A`, `GL1XA`, `CB`, `DB`, `RMI`, `PA_PH`, `UTCL1`, and `WGS`.
- Common perf selector layout: `PERF_SEL` at bits `0:9`, often `PERF_SEL1` at `10:19`, `CNTR_MODE` or `SPM_MODE` at `20:23`, and `PERF_MODE`/counter mode nibbles at high bits `24:31`.
- Secondary selector registers named `*_SELECT1` typically expose `PERF_SEL2`, `PERF_SEL3`, `PERF_MODE3`, and `PERF_MODE2`.
- Thread trace register fields under `SQ_THREAD_TRACE_*`, including buffer sizes/base address fields, trace control, SIMD/WGP/SA masks, token inclusion/exclusion, write pointer/status bits, finish/debug counters, and dropped packet counters.
- Clock-gating and power-control bitfields after `addressBlock: CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pwrdec`, including `GFX_ICG_*`, `CGTT_*`, `SQ_*_CLK_CTRL`, `ICG_SQ_CLK_CTRL`, `GFX_ICG_SX_CLK_CTRL*`, `GFX_ICG_TA_CTRL`, `GFX_ICG_TD_CTRL`, `DB_CGTT_CLK_CTRL_0`, `GFX_ICG_CB_CTRL`, and `GFX_ICG_RMI_CTRL`.

Dependencies are implicit: consumers must pair these masks with register address definitions from related AMDGPU ASIC register headers. The macros are raw numeric constants with `L` suffixes and do not depend on types, inline helpers, or functions in this chunk.

Integration role: this header supports low-level AMDGPU register programming, diagnostics, perf counter setup, thread tracing, and clock-gating control. Driver code can compose register values by shifting fields and applying these masks, or decode readback values from MMIO/register snapshots.

Risks:

- These constants are hardware ABI-like: incorrect mask/shift values can cause invalid MMIO programming, broken profiling, trace corruption, hangs, or power-management regressions.
- Many register families share similar layouts but not all fields are identical; for example some counters expose only `PERF_SEL`, while others include extra selector/mode fields.
- Some visible names include reserved fields or spelling quirks such as `DEPRICATED_RBIU_INPUT_OVERRIDE`; consumers should use the exact macro names.
- The chunk is partial and ends mid-line at `CGTT_PH_CLK_CTRL3__SOFT_OVERRIDE5_MASK`, so completeness cannot be verified from this prompt.

Study notes: treat this as generated register metadata, not hand-authored logic. When learning or modifying related code, first identify the register address header paired with this mask header, then trace how AMDGPU helpers apply `*_MASK` and `*_SHIFT` for perf counters, SQ thread trace, and clock-gating setup.

### Chunk 17: `chunk-30d0d4447a54-00017-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header. It defines `#define` constants for register field shifts and masks in GC 12.1.0 graphics hardware blocks. The visible region is entirely preprocessor data: no functions, types, includes, conditionals, or executable logic.

Purpose: provide symbolic bit positions for programming hardware registers without hard-coded literals. Each register block follows the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Important visible register groups include clock-gating and power-decode controls such as `GFX_ICG_TCP_CTRL`, `GFX_ICG_TCP_CTRL2`, `ICG_LDS_CLK_CTRL`, `GFX_ICG_UTCL1_CTRL`, `GFX_ICG_GRBMH_CTRL`, and `CGTT_SC_CLK_CTRL0` through `CGTT_SC_CLK_CTRL4`. These expose many `SOFT_OVERRIDE`, `STALL_OVERRIDE`, `PERFMON_OVERRIDE`, and hysteresis fields used to force or inhibit hardware clock gating behavior.

The chunk also covers GL1/cache and graphics-hypdec configuration: `ICG_GL1C_CLK_CTRL`, `GL1I_GL1R_MGCG_OVERRIDE`, `GL1XI_GL1XR_MGCG_OVERRIDE`, `ICG_GL1XC_CLK_CTRL`, `ICG_GL1A_CTRL`, `ICG_GL1XA_CTRL`, `GL1_PIPE_STEER_LSB/MSB`, `GL1_HASH_CFG`, shader-array disable masks, RB backend disable, RMI redundancy, and shader-rate configuration. These constants are ABI-adjacent in practice because their numeric values must match hardware register layout exactly.

A large portion is GCVM/UTCL2 virtual-memory register layout. Visible symbols include aperture/default address registers, L1/L2 TLB/cache controls, invalidate controls, fault controls/status/address registers, parity controls, debug registers, identity aperture registers, bank-selection controls, credit-safety registers, GPUVA VMID translation-assist request/response fields, VM context controls for contexts `0` through `15`, context disable bits, and invalidate engine semaphore/request fields. The repeated `GCVM_CONTEXTn_CNTL` and `GCVM_INVALIDATE_ENGn_REQ` definitions encode identical layouts per context or engine.

Dependencies are implicit: consumers must combine these masks and shifts with register address definitions from other headers and with AMDGPU MMIO helpers/macros elsewhere. This file supplies only field metadata; it does not define register addresses, access ordering, locking, polling semantics, or helper macros for packing/extracting fields.

Integration role: low-level AMD DRM driver code can include this header when programming GC 12.1.0 ASIC registers for clock gating, shader/cache topology, VM setup, fault reporting, TLB invalidation, and virtualization-related state. Correctness depends on matching this mask header to the corresponding ASIC register-address header and target hardware generation.

Risks:

- Values are hardware-contract constants; even a single wrong mask or shift can silently program the wrong bit.
- Several multi-bit fields sit next to one-bit flags, e.g. `GCVM_L2_PROTECTION_FAULT_STATUS_LO32`, `GCVM_L2_CNTL*`, and `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_*`; callers must shift values before masking.
- Some names expose reserved fields, such as `CGTT_SC_CLK_CTRL3__RESERVED_*` and `GL1_HASH_CFG__RESERVED_MASK`; writing reserved bits may be unsafe unless hardware documentation requires it.
- The chunk begins and ends mid-file, with the last visible line truncated at `GCVM_INVALIDATE_ENG11_REQ__LOG_REQUEST_MASK`, so this is not enough to validate header guards, file provenance, or the complete invalidate-engine set.

Study notes: treat this as generated register schema data. When reading code that uses it, look for paired address macros, helper macros that apply `*_MASK` and `*_SHIFT`, and any read-modify-write paths touching GCVM fault/invalidate or clock-gating controls. The most important conceptual groups in this chunk are clock-gating overrides, GL1/cache topology, VM aperture/context configuration, protection fault reporting, and TLB/cache invalidation.

### Chunk 18: `chunk-30d0d4447a54-00018-of-00018`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`

Partial view of an AMDGPU GC 12.1.0 ASIC register bitfield mask header. This chunk contains only preprocessor definitions: `*_SHIFT` and `*_MASK` constants for decoding or composing 32-bit hardware register fields. There are no functions, structs, includes, or executable logic visible.

Purpose: provide symbolic bit positions and masks for GPU virtual memory, L2 TLB/ATC, performance counters, virtualization, fault reporting, and shader queue wave debug/state registers. These constants are intended for low-level register access code elsewhere to avoid hard-coded bit arithmetic.

Important visible register groups:

- `GCVM_INVALIDATE_ENG12_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: request fields for per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection fault clearing, logging, 4K-only invalidation, and PDE3 invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `ENG17_ACK`: acknowledgement fields, with per-VMID ack bits and a semaphore bit.
- `GCVM_INVALIDATE_ENG*_ADDR_RANGE_LO32/HI32`: address range fields for invalidation engines, splitting logical page address range across low/high registers.
- `GCVM_CONTEXT0..15_PAGE_TABLE_BASE/START/END_ADDR_*`: VM context page table base and logical page-number boundaries.
- `GCVM_L2_CONTEXT*_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: cache fragment size and bank-select fields per context.
- `GCMC_VM_*`, `GCVM_*`, `GCUTC_*`, `GCUTCL2_*`: VM aperture, ATS/ATC, IOMMU, PF/VF virtualization, XGMI, framebuffer, bypass, compression, and translation-fault controls.
- `GCMC_VM_L2_PERFCOUNTER*`, `GCUTCL2_PERFCOUNTER*`, `GC_ATC_L2_PERFCOUNTER*`, `GC_L2TLB_PERFCOUNTER*`: performance counter configuration, result control, counter high/low, event group selection.
- `GC_ATC_L2_*`: ATC L2 control, cache data, status, clock gating, fault control/status/address, and bank-select fields.
- `GC_L2TLB_*`: TMZ, retry timeout status, memory type encoding, compression enable, reserved-space encoding status, ECC control.
- `SQ_*`: shader queue debug and wave state registers, including active/idle waves, mode/status, GPR/LDS allocation, instruction buffer status, performance snapshot data, exception flags, trap controls, scratch base, hardware IDs, XNACK state, PC, TTMP, M0, and EXEC registers.

Dependencies and integration role: this header depends only on the C preprocessor. It is an ABI/binary-tooling-relevant contract between driver code and GC 12.1.0 hardware register layout. Consumers likely combine these masks with register read/write helpers from AMDGPU code, but those helpers are not visible in this chunk.

Risks:

- Values must exactly match hardware documentation; a wrong mask or shift can silently corrupt VM invalidation, fault handling, performance counter setup, or debug state interpretation.
- Heavy repetition across engines, contexts, and counters increases copy/paste risk.
- Constants use `L` suffixes; callers should ensure register operations use compatible unsigned-width types to avoid signedness surprises on fields touching bit 31, such as `0x80000000L`.
- This is a partial chunk near the file end, so earlier definitions, include guards, naming conventions, and register address definitions are not visible here.

Study notes: read this file alongside the matching register-offset header, because this mask header defines field layout but not register addresses. The repeated `ENG0..17`, `CONTEXT0..15`, and `PERFCOUNTER0..15` patterns are useful for validating generated code or table-driven register programming. For debugging GPU VM faults, the most relevant visible fields are `GC_ATC_L2_FAULT_STATUS`, `GC_ATC_L2_FAULT_ADDR_*`, `GC_L2TLB_RETRY_TIMEOUT_STATUS_*`, and the invalidate request/ack pairs.
