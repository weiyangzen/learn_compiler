# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Chunk count: 17

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00001-of-00017_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00002-of-00017_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00003-of-00017_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00004-of-00017_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00005-of-00017_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00006-of-00017_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00007-of-00017_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00008-of-00017_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00009-of-00017_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00010-of-00017_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00011-of-00017_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00012-of-00017_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00013-of-00017_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00014-of-00017_research.md` |
| 15 | 3670016-3932160 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00015-of-00017_research.md` |
| 16 | 3932160-4194304 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00016-of-00017_research.md` |
| 17 | 4194304-4345221 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h/chunk-91db339c0fb8-00017-of-00017_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-91db339c0fb8-00001-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

**Purpose:** Hardware register bitfield definition header for AMD GC 11.0.0 SDMA blocks. This chunk defines preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. It contains no functions, types, or runtime logic.

**Important symbols/configuration:** The visible portion starts with an include guard `_gc_11_0_0_SH_MASK_HEADER` and covers `addressBlock: gc_sdma0_sdma0dec`, then begins `gc_sdma0_sdma1dec`. Most content is for `SDMA0_*` registers: global control/status, timestamps, power, watchdog, ECC/EDC, clock gating, UTCL1 translation/invalidation/XNACK status, queue reset/status, and queue-specific programming for queues `0` through `7`.

Key repeated queue fields include `*_RB_CNTL`, `*_RB_BASE(_HI)`, `*_RB_RPTR/WPTR(_HI)`, `*_IB_CNTL`, `*_IB_BASE_*`, `*_DOORBELL*`, `*_SCHEDULE_CNTL`, `*_RB_AQL_CNTL`, `*_PREEMPT`, and `*_MIDCMD_*`. These encode ring buffer enable/size, polling/writeback behavior, VMID, indirect buffer state, doorbell enable/capture/offset, AQL mode, preemption, and saved mid-command data.

**Dependencies:** This header has no visible `#include`s and depends only on the C preprocessor. The macros are raw constants with hexadecimal masks, usually 32-bit register masks with an `L` suffix.

**Integration role:** The visible role is to provide bit positions and masks for low-level AMD DRM GPU register programming. Code that reads or writes GC 11.0.0 SDMA MMIO/register values would combine these masks and shifts with register addresses defined elsewhere. The file is ABI/binary-tooling relevant because these constants describe hardware-visible bit layouts.

**Risks:** This is mechanically repetitive and likely generated; hand edits are risky. A wrong shift or mask would silently program the wrong hardware bits. Reserved masks such as `SDMA0_CHICKEN_BITS__RESERVED_MASK`, `SDMA0_QUEUE_RESET_REQ__RESERVED_MASK`, and queue/control reserved fields should not be treated as usable feature bits. The chunk is partial: it ends while beginning `SDMA1_CNTL`, so SDMA1 coverage is incomplete here.

**Study notes:** Read the file by register family, not linearly. The most useful structure is: global SDMA engine controls first, memory translation/UTCL1 next, then per-queue register blocks. Queue blocks are nearly identical, so queue `0` can be studied as the template before comparing queues `1`-`7` for small field differences.

### Chunk 2: `chunk-91db339c0fb8-00002-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial generated-style C header defining bitfield `__SHIFT` and `__MASK` macros for AMD GC 11.0.0 SDMA hardware registers. This chunk is mostly SDMA1 register fields, then begins SDMA0/SDMA1 hyp-dec ucode fields near the end. It contains no functions, types, includes, or executable logic.

Purpose: provide the hardware register bit layout used by AMDGPU driver code to encode/decode SDMA control, status, queue, VM, interrupt, ECC/EDC, microcode, and doorbell registers. These macros are ABI-relevant because they describe the binary register interface between kernel driver code and GPU hardware.

Important visible symbol groups:

- `SDMA1_CNTL`, `SDMA1_CNTL1`: global SDMA1 control bits for traps, swap behavior, preemption, page fault/null/retry interrupts, performance counters, and idle/preempt interrupts.
- `SDMA1_STATUS*_REG`: status snapshots for SDMA engine state, queues, command execution, outstanding requests, clock-gating, XNACK fault flags, active queue IDs, and idle/stall indicators.
- `SDMA1_CHICKEN_BITS`, `SDMA1_CHICKEN_BITS_2`: tuning/workaround-style fields for burst behavior, combining, copy overlap, RAW checks, clock-gating overrides, FIFO watermarks, and polling behavior.
- `SDMA1_GB_ADDR_CONFIG`, `SDMA1_TILING_CONFIG`: graphics/memory addressing layout fields such as pipe count, interleave size, compressed fragments, shader engines, RBs, and PKRs.
- `SDMA1_UTCL1_*`: VM/TLB-facing control and diagnostics, including page behavior, invalidation, FIFO watermarks, read/write status, XNACK fault address/vector/flag reporting, and invalidation descriptors.
- `SDMA1_QUEUE_STATUS0`, `SDMA1_QUEUE_RESET_REQ`, `SDMA1_QUEUE{0..7}_*`: per-queue ring buffer, indirect buffer, context status, doorbell, schedule, preempt, AQL, write-pointer polling, CSA, and mid-command state fields.
- `SDMA1_EDC_*`, `SDMA1_FED_STATUS`: error-detection/correction configuration, counters, clear controls, and fetch/data ECC status bits.
- `SDMA1_UCODE_CHECKSUM`, `SDMA1_UCODE1_CHECKSUM`, `SDMA0_UCODE_*`, `SDMA1_UCODE_*`: microcode address/data/checksum fields; the chunk ends mid-definition at `SDMA1_UCODE_DATA__VALUE__SHIFT`.

Dependencies and integration role: the visible code depends only on the C preprocessor. In normal use, driver code combines these masks and shifts with register address definitions from companion ASIC register headers to read, write, set, clear, or extract individual hardware fields. The repeated queue macros suggest consumers can either address queues explicitly or generate per-queue logic elsewhere, but this file itself provides only constants.

Risks: incorrect mask/shift values would directly corrupt hardware programming. Several fields are reserved, so callers must avoid writing arbitrary values through broad masks like `RESERVED_MASK`. Many address fields have alignment encoded in the shift/mask, for example low-address fields shifted by `0x2` or `0x5`; ignoring that can produce misaligned ring/IB/doorbell/CSA addresses. Queue blocks are highly repetitive, making copy/paste drift hard to spot. The chunk is partial, starting after an earlier SDMA1 field and ending before completing `SDMA1_UCODE_DATA`, so boundary context and header guards are not visible.

Study notes: read each macro pair as `field_value = (reg & MASK) >> SHIFT`, and write as `(value << SHIFT) & MASK`. Queue registers 0 through 7 share nearly identical layouts for RB, IB, context, doorbell, AQL, preempt, and mid-command data. VM/XNACK fields are central for page fault diagnostics. AQL and mid-command preemption fields indicate interaction with command scheduling and context switching.

### Chunk 3: `chunk-91db339c0fb8-00003-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for the GC 11.0.0 graphics block. It defines C preprocessor macros for register field shifts and masks, using the consistent pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion contains only constants, no functions or executable logic.

Important areas covered in this chunk:

- SDMA fields for microcode access, F32 control, and performance counters:
  `SDMA0_PERFCNT_*`, `SDMA1_PERFCNT_*`, `SDMA*_PERFCOUNTER*_SELECT`, counter low/high result fields, and SDMA reset/status-related bits.
- GRBM fields for global graphics register bus management:
  `GRBM_STATUS`, `GRBM_STATUS2`, `GRBM_STATUS3`, per-shader-engine status registers `GRBM_STATUS_SE0` through `SE5`, read/write error reporting, soft reset bits, interrupt control, scratch registers, fence ranges, and power-control fields.
- CP fields for command processor diagnostics:
  `CP_CPC_STATUS`, `CP_CPF_STATUS`, `CP_BUSY_STAT`, stalled/busy status registers, ring read/write pointer fields, ROQ/STQ/MEQ thresholds and availability, debug index/data registers, privilege violation address registers, and command index/data fields.
- PA/VGT/GE fields for primitive assembly and geometry:
  FIFO depths, UTCL1 status/control, geometry rate controls, shader-array disable masks, GE status/control, PA clip/su status, and PA enhancement flags.
- SQ/SQC/LDS/SP fields for shader core control and diagnostics:
  cache configuration, arbitration, DSM/error injection controls, watchpoint address/control registers, indirect SQ access registers, and SQ command fields.
- SPI/SX shader interface fields:
  SX debug, SPI wave lifetime counters/limits/status, load-balancing counters, export/scoreboard buffer sizes, active wave counts, trap screen base/mask registers, and GPR minimum fields.
- TD/TA texture/data path fields at the end of the chunk:
  status, scratch, TA control, and `TA_CNTL_AUX` texture behavior/determinism-related flags.

Dependencies are implicit: this header is meant to be included by AMDGPU driver code that already knows the corresponding register addresses, likely from a paired offset header. These macros provide bit layout only; callers combine them with register read/write helpers elsewhere. The suffixes `L` and occasional `UL` make these constants usable in C integer expressions for 32-bit register manipulation.

Integration role: this file is ABI/binary-tooling relevant because each mask and shift encodes hardware contract details. Driver initialization, reset flows, performance counter setup, fault reporting, debug dumps, and low-level GPU bring-up code can depend on these exact bit positions.

Risks:

- Incorrect mask/shift values would silently program or decode the wrong hardware bits.
- Many registers have repeated patterns across instances, such as SDMA0/SDMA1 and `GRBM_STATUS_SE*`; copy/paste or generation errors are plausible and hard to detect by inspection alone.
- Some fields are marked `RESERVED`, `OBSOLETE`, `ECO_SPARE`, or debug/error-injection related. Using them outside documented flows could destabilize hardware.
- The chunk starts and ends mid-file, so include guards, provenance comments, paired address definitions, and later completion of `TA_CNTL_AUX` are not visible here.

Study notes:

- Treat this as generated hardware metadata, not hand-authored driver logic.
- Read macros in pairs: shift tells where a field starts, mask tells its width and location.
- Status registers are primarily for polling or diagnostics; control/reset/error-injection registers have side effects.
- To understand actual behavior, inspect call sites that reference these macros together with register address macros and MMIO access helpers.

### Chunk 4: `chunk-91db339c0fb8-00004-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated bitfield-definition header for AMD GC 11.0.0 registers. It does not implement logic; it defines `__SHIFT` and `__MASK` macros that other DRM/AMDGPU code uses to pack, extract, and validate MMIO register fields for several hardware blocks. In this slice, the visible blocks are the tail of `TA`, then `gc_gdsdec`, `gc_rbdec`, `gc_gceadec`, and `gc_gceadec2`.

Important symbols and configuration:
- `TA_*` macros cover tessellation/addressing status and scratch fields, especially `TA_STATUS__*_BUSY*` and FIFO-empty flags for low-level pipeline-idle/polling logic.
- `GDS_*` macros describe Global Data Share control/status, protection faults, ECC/EDC counters, and DSM/error-injection controls. Notable fields include `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`, `GDS_EDC_*`, `GDS_DSM_CNTL`, and `GDS_DSM_CNTL2`, which are directly relevant to fault reporting and hardware validation flows.
- `DB_*` macros cover the depth-buffer/render-backend debug and tuning surface: `DB_DEBUG[2-7]`, stutter controls, credit/watermark limits, FIFO depths, burst behavior, exception control, and clock-gating overrides. Many fields are clearly “debug/chicken bits” that can materially alter DB scheduling, compression, cache, and synchronization behavior.
- `CC_RB_*`, `GB_*`, and `CB_*` macros define render-backend redundancy/backend disable, global address config, GPU ID, and color-buffer/cache/DCC tuning. `GB_ADDR_CONFIG*` and `GB_BACKEND_MAP` are especially integration-critical because they encode topology assumptions such as pipe count, shader engines, and RB layout.
- `GCEA_*` macros define arbitration, client-to-group mapping, priority/aging/urgency, tag/credit reservation, latency sampling, MAM controls, ECC/EDC, DSM irritator/error injection, and burst throttling for DRAM/GMI/IO traffic classes. These are highly ABI-relevant because they encode exact hardware scheduling fields.

Dependencies and integration role:
- This header depends on consumers that know the register addresses and perform MMIO reads/writes; those consumers are not shown here.
- The macros are part of the hardware-programming contract between the AMDGPU driver and GC 11.0.0 silicon. They are likely used in register init tables, debug paths, fault handlers, power/perf tuning, and bring-up code.
- Because values are split into `SHIFT` and `MASK`, callers must compose writes correctly; the header itself provides no helper functions or type safety.

Risks:
- Hardware-version specificity is strict: these masks are only safe for the exact GC/IP block version implied by the file name.
- Many fields are marked `UNUSED`, `RESERVED`, `SPARE`, or are plainly debug-only/chicken-bit controls; accidental writes can cause hard-to-debug behavioral changes.
- The chunk includes many fault-injection/DSM/EDC controls (`*_ENABLE_ERROR_INJECT*`, irritator data, single-write toggles). These are dangerous outside validation or lab tooling.
- Topology/config registers like `GB_ADDR_CONFIG`, backend maps, and arbitration priorities can create silent misconfiguration if packed with the wrong shift/mask pairing.

Study notes:
- Read this file as a schema, not code: each register is represented by a cluster of `FIELD__SHIFT` and `FIELD_MASK` macros.
- Group the chunk by block: `GDS` for shared-memory/fault/ECC, `DB/CB/GB/CC_RB` for render backend and depth/color pipeline controls, `GCEA` for memory/interconnect arbitration and error tracking.
- For later source study, the most meaningful downstream usage to trace would be writes to `GDS_PROTECTION_FAULT*`, `DB_DEBUG*`, `GB_ADDR_CONFIG*`, `CB_DCC_CONFIG*`, and `GCEA_*PRI_*`/`*CREDITS*` registers, since those affect observable hardware behavior rather than just exposing counters.

### Chunk 5: `chunk-91db339c0fb8-00005-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask/shift header for GC 11.0.0. It defines `#define` constants mapping hardware register fields to bit shifts and masks. There is no executable logic here; its purpose is to let driver code compose, update, and decode MMIO register values without hard-coded bit positions.

Important visible register groups include:

- `GCEA_*`: error injection, GL2C/XBR credits and burst behavior, probe mapping/status, EDC counters, and SDP enablement.
- `RMI_*`: RMI control/status, UTCL1 interaction, xbar arbitration, scoreboard flush/invalidation status, clock control, GLX client ID mapping, spare/debug controls, and redundancy repair fields.
- `GCR_*` / `PMM_*`: PIO access and PMM flush/timer/interrupt status controls.
- `UTCL1_*`: UTCL1 bypass, forced invalidation, page-size configuration, allocation logging, and busy/status bits.
- `GCMC_VM_*`: framebuffer/system aperture, top-of-DRAM, local sysmem/FB ranges, VM steering, noalloc policy, and L1 TLB controls.
- `GCVM_L2_*` / `GCUTCL2_*`: VM L2 cache enablement, invalidation, parity, protection fault policy/status, identity aperture addresses, cache dump tooling, credit safety, and translation assist request/response fields.
- `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`: repeated per-context VM page-table and fault policy masks.
- `GCVM_INVALIDATE_ENG*`: repeated invalidate engine semaphores and request field layouts. The chunk ends mid-definition at `GCVM_INVALIDATE_ENG9_REQ__LOG_REQUEST_M`, so this source view is incomplete.

Dependencies are implicit C preprocessor consumers in AMDGPU driver code. These constants are meant to pair with register address headers and common bitfield helpers/macros elsewhere in the driver. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the right-shift amount, and `REGISTER__FIELD_MASK` gives the unshifted field mask.

Integration role: this file is ABI/binary-tooling-relevant because incorrect masks or shifts would program GPU hardware registers incorrectly. Driver initialization, VM fault handling, TLB/cache invalidation, clock gating, error handling, and diagnostic paths can all depend on these constants matching the ASIC register specification exactly.

Risks and study notes:

- Treat the file as generated hardware interface data, not handwritten logic. Manual edits are high risk unless synchronized with the authoritative register database.
- Many fields are repeated across contexts or invalidate engines; repetition is intentional and should not be refactored away inside this header.
- Several masks cover wide fields such as VMID/client-id bitmaps, aperture addresses, and fault interrupt enable maps; consumers must shift values before OR-ing and should mask inputs.
- Status/control fields can include write-one-to-clear or side-effect semantics, but this chunk only exposes masks/shifts, not access rules.
- The chunk begins and ends inside the file, so include guards, license text, earlier register groups, and later invalidate definitions are not visible here.

### Chunk 6: `chunk-91db339c0fb8-00006-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial view of an AMDGPU ASIC register mask header for GC 11.0.0. This chunk defines C preprocessor constants for register bit shifts and masks, not executable logic. The constants encode hardware ABI details used by driver code to compose, decode, and validate MMIO/register values.

Purpose:
- Provides `__SHIFT` and `_MASK` macros for fields in GCVM, GCVML2, shader pipeline, and compute registers.
- Enables register programming without hard-coded bit positions in driver implementation files.
- Covers virtualization/MMU invalidation, page table contexts, performance counters, shader program resources, compute dispatch, and SR-IOV-style PF/VF mappings visible in this chunk.

Important symbol groups:
- `GCVM_INVALIDATE_ENG10_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: per-engine VM invalidation request fields, including VMID bitmap, flush type, L2/L1 PTE/PDE invalidation flags, fault-status clearing, logging, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `ENG17_ACK`: acknowledgement/semaphore fields for invalidation completion.
- `GCVM_INVALIDATE_ENG*_ADDR_RANGE_LO32/HI32`: logical page address range fields used with invalidation engines.
- `GCVM_CONTEXT0..15_PAGE_TABLE_BASE/START/END_ADDR_*`: per-context page table base and logical page range fields.
- `GCVM_L2*_PTE_CACHE_FRAGMENT_SIZES`: L2 PTE cache fragment sizing and bank selection fields.
- `GCVML2_*PERFCOUNTER*`, `GCMC_VM_L2_PERFCOUNTER*`, `GCUTCL2_PERFCOUNTER*`: VM/L2 performance counter value and selector/configuration registers.
- `GCMC_VM_FB_SIZE_OFFSET_VF0..15`: virtual function framebuffer size/offset fields.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`: VMID translation bypass/GPA mode and translation assist control.
- `GCMC_VM_MARC_*`: MARC base, relocation, length, readonly/enable, and PF/VF mapping fields for indices `0..15`.
- `GCUTC_TRANSLATION_FAULT_CNTL0/1`: default physical page address and attributes for translation fault handling.
- `SPI_SHADER_*_PS/GS/HS/LS/ESGS/LSHS`: shader program resource, checksum, user data, request control, accumulator, meshlet, and memory base fields.
- `COMPUTE_*`: compute dispatch setup, program address/resources, thread dimensions, VMID, resource limits, CU/thread management, relaunch, wave restore, user data, and dispatch tunnel/end registers.

Dependencies:
- This header depends only on the C preprocessor and integer literal semantics.
- It is intended to pair with corresponding register offset headers and common AMDGPU register helpers that apply masks/shifts.
- Macro naming implies generated register database input; consumers must know the matching register address macro from elsewhere.

Integration role:
- Used by AMDGPU kernel driver code when programming GC 11 hardware registers.
- Serves as a binary-interface contract with GPU hardware: bit positions and masks must exactly match silicon documentation.
- Likely included indirectly by GC/VM/compute/shader setup paths that write packed register values.

Risks:
- Any incorrect mask or shift can silently corrupt hardware programming, especially VM invalidation, page-table bounds, shader resource setup, or compute dispatch.
- Repeated indexed blocks are easy to update inconsistently; this chunk shows many near-identical `0..15` and `0..17` families.
- Some fields use full-width masks such as `0xFFFFFFFFL`; callers must avoid undefined or lossy behavior from signed/width assumptions on unusual build targets.
- Reserved fields are still exposed as masks in places, so driver code must avoid setting reserved bits unless hardware documentation requires it.
- This is a partial file view and begins/ends mid-content, so include guards, generation metadata, and adjacent register families are not visible here.

Study notes:
- Read macros as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- To set a field, callers typically shift a value by `__SHIFT` and apply the matching `_MASK`.
- The chunk is organized by hardware `addressBlock` comments, which are useful anchors: `gc_gcvml2*`, `gc_gcvmsharedhvdec`, `gc_gcvml2pspdec`, and `gc_shdec`.
- The GCVM sections are central for GPU virtual memory and invalidation behavior.
- The `SPI_SHADER_*` and `COMPUTE_*` sections are relevant when studying how shader binaries and compute dispatch packets become programmed hardware state.

### Chunk 7: `chunk-91db339c0fb8-00007-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated AMD GPU register bitfield header for GC 11.0.0. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion covers command processor, shader processor input, and HQD/MQD queue programming fields.

Important visible groups:

- `gc_cppdec`: command processor fields for CU mask addressing, ring buffers, interrupt enable/status, VMID reset/preempt/status, doorbells, UTCL1 fault controls, ECC/fatal error reporting, soft reset, DMA watchpoints, SDMA coordination, suspend/resume, DDID, and GFX HQD/MQD control.
- `gc_spipdec`: SPI arbitration, pipe percentage controls, per-VMID debug/trap controls, compute queue reset, and wavefront context save.
- `gc_cpphqddec`: compute HQD/MQD queue state, persistent state, queue priority/quantum, PQ base/read/write pointers, doorbell control, and PQ control fields. The chunk ends mid-definition at `CP_HQD_PQ_CONTROL_`.

Key symbols are consistently named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These are intended to be combined with register access helpers elsewhere, likely using companion address headers and AMDGPU macros. Examples of high-risk hardware-facing fields include `CP_RB*_CNTL`, `CP_INT_CNTL*`, `CP_HQD_*`, `CP_GFX_HQD_*`, `CP_RB_DOORBELL_CONTROL`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_DMA_WATCH*`, `CP_VMID_RESET`, and `CP_SOFT_RESET_CNTL`.

Dependencies are purely preprocessor-level: this file depends on consumers knowing the matching register addresses and using the masks/shifts correctly. There are no includes, functions, structs, or runtime checks visible in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code uses these constants to encode/decode 32-bit MMIO register values for AMD GC 11.0.0 command queues, interrupts, memory fault reporting, scheduling, and queue doorbell behavior.

Risks and study notes:

- Many fields encode alignment by shifting low address bits away, for example address fields with shifts `0x2`, `0x3`, `0x6`, `0x7`, or `0xc`; misuse can silently program truncated or misaligned GPU addresses.
- Reserved fields are explicitly named in some registers. Consumers should avoid writing nonzero reserved bits unless existing driver code proves it is intentional.
- Ring/HQD fields are duplicated across `RB0`, `RB1`, generic `RB`, GFX HQD, and compute HQD variants; similar names do not guarantee identical masks.
- Interrupt enable and status masks mirror each other across global, ring, ME/pipe, and CPC registers, but available bits differ by ring/pipe.
- The `L` suffix makes constants long integers; consumers should still use fixed-width unsigned types when composing MMIO values to avoid signedness surprises around high-bit masks like `0x80000000L`.
- Because this is generated hardware metadata, manual edits are risky unless synchronized with the source register database.

### Chunk 8: `chunk-91db339c0fb8-00008-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial view of an AMDGPU generated register bitfield header for GC 11.0.0 hardware. This chunk contains `#define` constants for register field shifts and masks, used by driver code to compose, update, and decode 32-bit GPU MMIO/register values without hard-coded bit arithmetic.

Purpose and integration role: the file is ABI/binary-tooling-relevant hardware description data. It does not implement behavior itself; it supplies stable symbolic names for register layouts consumed by AMD DRM/KFD/AMDGPU code when programming queues, memory/resource partitions, cache/QoS controls, depth-buffer state, scissor state, and render target masks. Correctness depends on exact agreement with the GPU register spec.

Important visible register groups:

- `CP_HQD_*`: compute hardware queue descriptor fields for packet queues, indirect buffers, IQ/EOP queues, dequeue/suspend state, MQD control, context save areas, GDS resource state, and queue errors.
- `TCP_WATCH[0-3]_*`: texture/cache processor watchpoint address/control fields, including `ADDR`, `MASK`, `VMID`, `MODE`, and `VALID`.
- `GDS_*`: global data share VMID base/size allocation, GWS resource assignment/reset, OA reset masks, context-switch counters/status, and memory clean status.
- `GUS_*`: arbitration, QoS, credit, latency sampling, error status, L1 channel counters, DRAM/IO priority configuration, and SDP request/control fields.
- `DB_*`, `PA_SC_*`, `CB_*`, `TA_*`, `COHER_*`: graphics pipeline state masks for depth/stencil/render control, HTILE/base addresses, scissor rectangles, clip rectangles, edge rules, target/shader masks, texture base address, and coherent destination bases.

Naming convention is consistent:  
`REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-shifted mask. Single-bit fields use one-bit masks; multi-bit fields expose packed ranges such as `DB_RENDER_OVERRIDE__MAX_TILES_IN_DTT_MASK` or `GUS_SDP_VCC_RESERVE0__VC*_CREDITS_MASK`.

Dependencies are purely preprocessor-level. This chunk has no includes, functions, structs, enums, or build logic visible. It depends on consumers using the macros with matching register address definitions elsewhere, likely companion `*_d.h`/offset headers not visible in this prompt.

Risks:

- Any incorrect mask/shift silently corrupts GPU register programming and can cause hangs, invalid memory accesses, rendering errors, or scheduler failures.
- Several fields are marked `UNUSED` or `RESERVED_FIELD_*`; writing nonzero values to reserved bits may be unsafe unless hardware documentation explicitly requires it.
- Many address fields are alignment-encoded, e.g. shifts of `0x2`, `0x7`, `0xc`, or names like `BASE_256B`; callers must pass addresses in the expected granularity.
- The chunk begins mid-definition (`_QUEUE_SIZE_MASK`), so nearby context and the full register name for that first macro are unavailable.

Study notes: treat this as generated hardware interface data, not hand-authored logic. When reading call sites, look for helpers that combine values as `(value << SHIFT) & MASK`, and verify that queue, VMID, GDS, DB, and scissor programming paths use the matching GC 11.0.0 register generation. Reserved/unused fields and high-address companion registers are the highest-value areas to audit for ABI correctness.

### Chunk 9: `chunk-91db339c0fb8-00009-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

**Purpose:** This chunk is a generated-style AMD GPU register field header for GC 11.0.0 shader/graphics hardware. It defines C preprocessor constants for register bitfield shifts and masks, letting driver code compose, extract, or validate 32-bit MMIO/packet register values without hard-coded bit positions.

**Important symbols/configuration:** The visible definitions cover many graphics pipeline blocks:

- `PA_SC_*`: viewport scissor rectangles, viewport Z min/max, raster/tile steering, VRS rate surface/feedback base and cache controls.
- `PA_CL_*`: viewport scale/offset registers for viewports 0-15, user clip planes, clipping/VTE/VS output controls, NaN/Inf handling, point size/radius state, NGG control.
- `SPI_*`: pixel shader input controls `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, shader export formats, interpolation, barycentric control, scratch base, temporary ring sizing.
- `CB_*` / `SX_*`: color buffer blend constants, blend controls for MRT0-MRT7, color/depth interaction, downconvert and blend optimization controls.
- `DB_*`: depth/stencil state including stencil ops, depth control, EQAA, shader depth/stencil export behavior.
- `VGT_*` / `GE_*`: draw initiator, DMA base, primitive reset index, event address, geometry output limits.
- Small command/context fields: `CP_PIPEID`, `CP_RINGID`, `CP_VMID`, `CP_PERFMON_CNTX_CNTL`, `CONTEXT_RESERVED_REG*`.

The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the masked field position. Full-width data registers use shift `0x0` and mask `0xFFFFFFFFL`.

**Dependencies:** The chunk itself has no includes, functions, types, or executable code. It depends on consumers knowing the matching register addresses from companion headers and using these masks with kernel/driver bitfield helpers or manual shifts. The `L` suffix makes constants long integer literals, which matters in C expression typing.

**Integration role:** This header is ABI/binary-tooling-relevant because these constants encode the hardware programming interface. Driver command submission, GPU initialization, shader state setup, blend/depth/raster configuration, and register dumps can rely on these exact masks to produce hardware-visible binary values.

**Risks:** Values are hardware-contract data, so copy/paste or generation errors can silently program the wrong field. Repeated register families, such as 16 viewport states and 32 pixel shader input controls, are especially prone to off-by-one or missing-field drift. The chunk starts mid-definition and ends truncated at `PA_CL_NGG_CNTL__INDEX_BUF_EDGE_FLAG_ENA_MASK`, so this view alone is not sufficient to verify file guards, generation metadata, neighboring field continuity, or the complete `PA_CL_NGG_CNTL` masks.

**Study notes:** Treat this file as data, not logic. To understand a driver write, pair the register address macro with these `*_SHIFT`/`*_MASK` constants and decode fields one register at a time. Watch for repeated patterns: `SPI_PS_INPUT_CNTL_0..19` include point-sprite texture fields, while `20..31` visibly omit `PT_SPRITE_TEX` and `PT_SPRITE_TEX_ATTR1`, suggesting different field layouts within the same register family in this visible chunk.

### Chunk 10: `chunk-91db339c0fb8-00010-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial generated-style AMD GC 11.0.0 register bitfield header. This chunk contains `#define` constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. It is data-only C preprocessor ABI/hardware-description material: no functions, types, includes, or control flow are visible.

Important register groups visible include graphics pipeline state (`PA_*`, `VGT_*`, `GE_*`), depth/color backend state (`DB_*`, `CB_COLOR[0-7]_*`), command processor controls (`CP_MEC_CNTL`, `CP_ME_CNTL`, `CP_DEBUG_2`), GRBM targeting (`GRBM_GFX_CNTL`), shader/SQ runtime/debug/trap registers (`SQ_*`, `SH_MEM_*`), and several address blocks annotated in comments such as `gc_pfvf_cpdec`, `gc_pfvf_grbmdec`, `gc_pfvf_padec`, `gc_pfvf_sqdec`, and `gc_pfonly_cpdec`.

The most mechanically important symbols are the paired shift/mask definitions. Examples: `VGT_SHADER_STAGES_EN` encodes enabled shader stages, NGG/primitive-generation options, and wave32 enables; `PA_SC_AA_*` defines MSAA sample locations and masks; `PA_SC_BINNER_*` controls primitive binning, event handling, counters, and overrides; `CB_COLOR0` through `CB_COLOR7` repeat render-target base/view/info/attrib/DCC layout fields; `CP_ME_CNTL` and `CP_MEC_CNTL` expose halt, step, reset, pipe disable, and instruction-cache invalidation bits. The repeated color-target blocks imply consumers can program multiple render targets with slot-indexed register families, but this chunk only shows macro definitions, not the code that uses them.

Dependencies are implicit rather than textual: downstream AMDGPU driver code likely includes this header alongside register-address headers and helper macros that combine masks and shifts. The constants use `L`-suffixed integer literals and assume C preprocessor arithmetic. This file’s integration role is to provide stable symbolic names for programming GPU MMIO/register packets without embedding raw bit constants directly in driver logic.

Risks are mostly ABI and hardware-programming risks. A wrong mask or shift silently writes the wrong hardware field, which can cause rendering corruption, hangs, broken VM/queue selection, or debug/control-path failures. Reserved fields appear in several registers and should not be modified without authoritative hardware guidance. Some fields are security or privilege relevant, such as `CP_DEBUG_2__RCIU_SECURE_CHECK_DISABLE_MASK` and trap-screen lock bits. The chunk begins mid-line (`02L`) and ends with a truncated `CP_DEBUG_2__NOP_DISCARD_DISABLE_MASK` definition, so this view is not safe for full-file validation.

Study notes: treat this as generated register metadata, not hand-authored logic. When reading call sites, look for writes that combine these macros via shifts/masks and verify values are masked before insertion. Pay special attention to repeated register families (`CB_COLORn_*`, AA sample locations) and to address-block comments, because they group registers by hardware decoder/privilege domain.

### Chunk 11: `chunk-91db339c0fb8-00011-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 11.0.0. It defines `#define` constants for register field shifts and masks, with names following `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion covers several graphics/core address blocks: CP/HPD queue state, DIDT/EDC throttling, SPI debug/resource controls, TCP status/control, GDS, UTCL1/GCR/PMM, CAC power accounting, CU resource reservation, CP DMA/append/EOP/statistics registers, scratch registers, geometry/VGT controls, and early PA screen extent fields.

Important symbols are all preprocessor constants, not functions or data structures. Examples include `CP_HPD_STATUS0__QUEUE_STATE_MASK`, `DIDT_EDC_CTRL__EDC_EN_MASK`, `SPI_SHADER_RSRC_LIMIT_CTRL__WAVES_PER_SIMD32_MASK`, `TCP_STATUS__TCP_BUSY_MASK`, `GCR_CMD_STATUS__UTCL2_NACK_ERROR_MASK`, `GC_THROTTLE_CTRL__GC_EDC_STALL_EN_MASK`, `SPI_RESOURCE_RESERVE_CU_0__VGPR_MASK`, `CP_DMA_ME_CONTROL__VMID_MASK`, `CP_EOP_DONE_EVENT_CNTL__GCR_CNTL_MASK`, and `GRBM_GFX_INDEX__SE_BROADCAST_WRITES_MASK`. Most masks are 32-bit register fields with `L` suffix constants; paired `*_LO`/`*_HI` symbols expose split 64-bit addresses or counters.

The header depends only on the C preprocessor. It has no includes, types, inline helpers, or runtime logic in this chunk. Its integration role is to be consumed by AMDGPU driver code that programs or decodes hardware registers, usually together with corresponding register offset headers and register access macros. The shift/mask pairs allow call sites to compose register values, extract hardware status bits, and avoid hard-coded bit positions.

Configuration represented here is hardware-facing rather than build-time. Several groups are notable for driver behavior: CP queue and fence registers affect command processor synchronization; CP DMA fields encode VMID, TMZ, cache policy, volatility, source/destination selection, and byte counts; GCR/UTCL fields affect invalidation, translation, credits, and fault/control behavior; EDC/DIDT/CAC/throttle fields configure power, droop, stall patterns, counters, and overflow/status; SPI resource reservation fields describe per-CU VGPR/SGPR/LDS/wave/barrier reservation and enable masks.

Risks are typical for low-level register headers: a wrong mask or shift silently writes the wrong hardware bit, which can cause hangs, memory coherency bugs, broken throttling, invalid DMA behavior, or misleading status reads. Reserved fields are explicitly present in some registers and should not be casually written. Address fields often start at bit 2 or bit 3, implying alignment requirements that callers must honor. Several fields named `*_VOLATLE` appear misspelled as generated hardware names; code should use the exact macro spelling. The file is likely generated from ASIC register specs, so manual edits are risky unless synchronized with the source specification.

Study notes: read this as a map from symbolic hardware names to bit layouts. Pair every `*_MASK` with its matching `*_SHIFT`; masks show field width, while shifts show placement. Full-register masks like `0xFFFFFFFFL` usually indicate payload/counter/data registers. Repeated numbered families, such as `SPI_RESOURCE_RESERVE_CU_0` through `_15` or CAC weight registers, indicate replicated hardware instances. This chunk is partial, ending mid-definition at `PA_SC_SCREEN_EXTENT_MAX_0`, so do not assume completeness of the surrounding header from this view alone.

### Chunk 12: `chunk-91db339c0fb8-00012-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GC 11.0.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks only; there are no functions, types, includes, or executable logic visible. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, intended for packing, masking, and decoding 32-bit MMIO register values.

Important visible areas include PA/SC screen extent and trap-screen fields, SQ thread trace userdata, SQC cache invalidate/complete bits, DB occlusion counters, GDS read/write/burst/atomic/resource/output-allocator/streamout counters, SPI configuration and throttling controls, and a large `gc_cprs64dec` block for CP MES/MEC/GFX RS64 control. The CP blocks expose firmware/control-processor fields such as program counter starts, interrupt enable/pending/data registers, machine-state-style registers (`MSTATUS`, `MEPC`, `MCAUSE`, `MTVEC`, `MTIME`, etc.), cache invalidate/prime controls, process quantum controls, doorbell controls, local instruction/scratch apertures, VMID/cache policy fields, and repeated DC aperture base/mask/control entries.

Later address blocks define cache and fabric controls: `gc_gl1dec` GL1/UTCL0 status and VM translation/cache behavior, `gc_chdec` channel arbitration, burst, credit, and status fields, `gc_gl2dec` GL2 cache controls, writeback/invalidate, metadata/coherency/hash/priority knobs, response throttling, and lightweight counter controls, plus `gc_gl1hdec` arb/burst/credit fields and `gc_perfddec` performance counter low/high data registers.

Dependencies are purely textual: consumers must include this header and combine these constants with matching register addresses and register read/write helpers defined outside this chunk. The visible macros assume 32-bit register words and use `L`-suffixed hexadecimal masks, so callers need appropriate unsigned handling when shifting or comparing high-bit masks such as `0x80000000L`.

Integration role is hardware ABI support. These constants encode the bit layout expected by AMD GPU firmware and driver MMIO programming paths. They are relevant to low-level initialization, debugging, performance counter collection, cache/TLB operations, doorbell setup, interrupt handling, and command-processor/MES/MEC bring-up.

Main risks are silent hardware misprogramming if any mask or shift is wrong, copied to the wrong ASIC generation, or paired with the wrong register address. Reserved/unused fields are still defined in places, which can tempt callers to write bits that should remain preserved. Repeated aperture and pipe macros are mechanically similar, so off-by-one register selection is a realistic maintenance hazard. Study this file as declarative register metadata, not as behavior: the meaningful behavior comes from the driver code that applies these masks to real register accesses.

### Chunk 13: `chunk-91db339c0fb8-00013-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated AMD GPU register bitfield-mask header for GC 11.0.0 graphics-core registers. It contains only preprocessor macros defining bit shifts and masks for performance counters, perf-counter selection/control registers, draw-window controls, GRBM busy masks, SQ/SQG thread tracing, and related GPU profiling/debug hardware configuration.

Important symbol patterns:
- Counter value registers: many `*_PERFCOUNTER*_LO/H​​I__PERFCOUNTER_LO/H​​I_{SHIFT,MASK}` macros map full 32-bit low/high counter words, usually shift `0x0`, mask `0xFFFFFFFFL`.
- Counter select registers: repeated layouts such as `*_PERFCOUNTER*_SELECT`, `*_SELECT1` define packed event selectors and modes:
  - `PERF_SEL`, `PERF_SEL0..3`: commonly 9- or 10-bit event IDs.
  - `CNTR_MODE`, `PERF_MODE`, `SPM_MODE`: upper-nibble mode fields.
- Global/per-block perfmon control:
  - `CP_PERFMON_CNTL` controls perfmon and SPM state/sample enable.
  - `CPG/CPC/CPF_*` counters and latency/window selectors configure command processor sub-block measurements.
- GRBM selection:
  - `GRBM_PERFCOUNTER{0,1}_SELECT` and `_HI` expose busy/clean masks for blocks such as DB, CB, CP, GDS, TCP, GE, UTCL2, EA, RMI, SDMA, PH, PMM, GUS.
  - `GRBM_SE0..SE6_PERFCOUNTER_SELECT` define per-shader-engine busy masks.
- SQ/SQG:
  - `SQ_PERFCOUNTER0..15_SELECT` and `SQG_PERFCOUNTER0..7_SELECT` use narrower `PERF_SEL_MASK` values (`0x000001FFL`) plus `SPM_MODE`/`PERF_MODE`.
  - `SQ_PERFCOUNTER_CTRL`, `SQG_PERFCOUNTER_CTRL`, and `*_CTRL2` enable shader-stage filtering, ME pipe disables, force enable, and VMID masks.
- Thread trace:
  - `SQ_THREAD_TRACE_BUF{0,1}_BASE/SIZE`, `SQ_THREAD_TRACE_CTRL`, `MASK`, `TOKEN_MASK`, `WPTR`, `STATUS`, `STATUS2`, and draw/marker/dropped counters define SQ thread-trace buffer placement, filtering, status, and event counters.
- TCP filtering:
  - `TCP_PERFCOUNTER_FILTER`, `FILTER2`, and `FILTER_EN` define detailed filters for buffer/flat/dim/data format/num format/sw mode/sample count/opcode/cache-policy/compression/request mode fields.

Dependencies are implicit C preprocessor use only. This header depends on consumers using companion register-address definitions and standard bitfield helper conventions, but this chunk itself defines no functions, types, includes, or runtime logic.

Integration role: these macros are ABI-adjacent hardware-interface constants used by AMDGPU kernel code to compose MMIO register values safely and read back packed hardware fields. They are especially relevant for profiling, performance monitor setup, SQ thread tracing, and low-level GPU diagnostics on GC 11.0.0 ASICs.

Risks:
- The file appears machine-generated and highly repetitive; manual edits are risky because a single wrong mask/shift silently misprograms hardware.
- Several register layouts are similar but not identical, e.g. `SQ` uses 9-bit `PERF_SEL` while many other blocks use 10-bit masks.
- Some fields occupy high bits such as `0x80000000L`; consumers must use unsigned-width-safe operations to avoid sign/extension surprises.
- This chunk starts and ends mid-file, so surrounding include guards, naming context, and adjacent definitions are not visible.

Study notes:
- Treat macro names as `REGISTER__FIELD__SHIFT/MASK`.
- Pair each `*_SELECT` register with its corresponding `*_PERFCOUNTER*_LO/H​​I` value registers.
- For programming counters, identify event select field width first, then mode fields, then any enable/filter register needed for that block.
- For tracing, study `SQ_THREAD_TRACE_CTRL`, `MASK`, `TOKEN_MASK`, and buffer base/size registers together; they form one configuration surface.

### Chunk 14: `chunk-91db339c0fb8-00014-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GFX11/GC 11.0.0. It defines `#define` constants for register field shifts and masks, used by C code to compose, extract, or validate MMIO register values. The visible content is only macro data; there are no functions, structs, includes, or executable logic.

Important symbol families visible here:

- `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, `*_MODE`, `*_CFG`, and `*_CNTL`: performance counter selectors and control fields for GL2C, GL2A, GL1C, CHC, CHCG, CB, DB, RMI, GCR, PA_PH, UTCL1, GL1A, GL1H, CHA, and GUS blocks.
- `RLC_SPM_*`: streaming performance monitor ring setup, mux select programming, accumulation RAM/control/status, pause/status, clock counts, RSPM request/return operations, and command acknowledgement fields.
- `GRTAVFS_*`, `GRTAVFS_SE_*`, `RTAVFS_*`: RTAVFS address/data/control/status, target frequency/voltage, reset, PSM, and clock control masks for global and shader-engine variants.
- `CP_*_UCODE_*`, `CP_*_IC_*`, `CP_*_DC_*`, `CP_*BOUND_*`: command processor microcode RAM access and instruction/data cache base, bound, VMID, execution-disable, and cache-policy field definitions.
- `RLC_*`: run-list controller control/status, timers, clock gating, power gating, doorbells, UTCL1 controls/errors, interrupts, SRM indexed access, semaphores, shader profiling, and miscellaneous general-purpose registers.

Dependencies are implicit: driver code including this header must pair these masks/shifts with register address definitions from nearby generated ASIC headers. The macros use the common AMD naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, enabling generic helpers such as “set field by mask/shift” patterns elsewhere in the DRM AMDGPU stack.

Integration role: this header is ABI-adjacent hardware interface metadata. It lets the kernel program GC 11.0.0 hardware registers without embedding numeric bit layouts inline. The visible areas cover performance monitoring, power/clock gating, RLC firmware/control paths, CP firmware/cache setup, doorbell routing, and error/status inspection.

Risks and sharp edges:

- The chunk begins mid-definition (`SEL1__SHIFT`), so earlier context is missing.
- These values must match silicon documentation exactly; a wrong mask or shift can silently program unrelated hardware bits.
- Reserved masks are defined and should generally be preserved or written only according to hardware requirements.
- Some related fields have nonuniform naming/order, for example `CB_PERFCOUNTER0_SELECT1__PERF_MODE3__SHIFT` at `0x18` and `PERF_MODE2__SHIFT` at `0x1c`, unlike several earlier blocks where mode2 precedes mode3.
- Several masks omit the `0x` width pattern consistency seen elsewhere, e.g. `RLC_SERDES_CTRL__BPM_BROADCAST_MASK 0x000001L`; consumers should treat them as numeric constants, not infer field width from formatting.

Study notes: read this as a register map, not normal handwritten code. Group by prefix first (`RLC`, `CP`, `GRTAVFS`, performance block names), then by register, then by field. For any driver behavior investigation, search for the register macro prefix in source files to see which fields are actually written or polled.

### Chunk 15: `chunk-91db339c0fb8-00015-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 11.0.0. It contains only preprocessor constants, mostly `__SHIFT` and `_MASK` pairs, used by driver code to compose, extract, and test fields in 32-bit MMIO registers. No functions, structs, includes, or runtime logic are visible here.

Important register groups visible:

- `RLC_SPP_*`: shader/power/profiling related fields, including SPP status, private-level counters, stall/reset controls, CAM access, global shader IDs, and doorbell data.
- `RLC_RLCP_*` and `RLC_XT_*`: doorbell range/control/status/data fields and Xtensa/LX6 core control/status/interrupt registers.
- Residency counters: `RLC_POWER_RESIDENCY_*`, `RLC_CLK_RESIDENCY_*`, `RLC_DS_RESIDENCY_*`, `RLC_ULV_RESIDENCY_*`, `RLC_PCC_RESIDENCY_*`, and `RLC_GENERAL_RESIDENCY_*`, with common `RESET`, `ENABLE`, ACK, overflow, event, and reference counter fields.
- Interrupt handling: `RLC_GFX_IH_*`, `RLC_RLCS_*_INT_*`, `RLC_SPM_INT_*`, `RLC_CP_EOF_INT`, spare interrupt registers, and SDMA interrupt status/info controls.
- Power/clock gating: `RLC_MEM_SLP_CNTL`, `RLC_RLCS_CGCG_*`, `RLC_RLCS_*_DS_CNTL`, many `CGTT_*_CLK_CTRL`, `SQ_*_CLK_CTRL`, `TA_CGTT_CTRL`, `CB_CGTT_SCLK_CTRL`, and `ICG_*` override masks.
- Firmware/boot/IMU interfaces: `RLC_IMU_BOOTLOAD_*`, `RLC_IMU_RESET_VECTOR`, `RLC_RLCS_BOOTLOAD_*`, `RLC_RLCS_IMU_*`, and RLC/IMU message toggle/status/register RAM access fields.
- Virtualization/control paths: `RLC_RLCV_*`, `RLC_SMU_*`, `RLC_SAFE_MODE`, `RLC_RLCS_IOV_*`, and PF/VF decode block fields.

The visible address block comments partition the constants into hardware register spaces: `gc_rlcsdec`, `gc_pfvfdec_rlc`, and `gc_pwrdec`. These comments are important study anchors because the macro names alone are dense; the block labels indicate whether a field belongs to RLC secure/decode, PF/VF-visible RLC registers, or power/clock-control registers.

Dependencies are implicit rather than explicit. Consumers are expected to include this header alongside matching register-offset headers and use the masks with AMDGPU register access helpers. The constants assume 32-bit register values and conventional AMD bitfield operations: `(value & MASK) >> SHIFT` for reads and `(field << SHIFT) & MASK` for writes.

Risks and maintenance notes:

- This file is ABI/hardware-contract sensitive. A wrong shift or mask can program the wrong hardware bit, causing hangs, failed bootload, interrupt loss, or incorrect power-gating behavior.
- Many masks include reserved bits. Driver code should avoid writing reserved fields unless hardware documentation requires preserved values.
- Several registers use repeated layouts with small differences, such as `RLC_GPM_STAT` versus `RLC_RLCS_GPM_STAT`, and `RLC_RLCV_SAFE_MODE` versus `RLC_SMU_SAFE_MODE`; copy/paste errors are easy.
- The chunk begins mid-definition and ends mid-register, so the full header context, include guard, generated provenance, and remaining fields are not visible.
- Some field names preserve hardware spelling/capitalization quirks, e.g. `DYMANIC_WGP_STATUS_CHANGED` and `CMP_power_status`; consumers must use exact macro names.

Study notes: treat this header as a hardware register map, not algorithmic code. Learn it by register subsystem: RLC/SPP profiling, doorbells, interrupts, residency counters, boot/IMU messaging, and clock/power gating. When tracing driver behavior, pair these masks with the corresponding register-address header and search for the exact macro names in register read/write call sites.

### Chunk 16: `chunk-91db339c0fb8-00016-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial generated AMD GPU register bitfield-mask header for GC 11.0.0. This chunk contains only `#define` constants, mostly paired as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, used to pack, unpack, and modify MMIO register fields safely in driver code.

Visible address blocks include `gc_hypdec`, `gc_pspdec`, `gc_gfx_imu_gfx_imudec`, `gc_gfx_imu_gfx_imu_pspdec`, and `gccacind`. The chunk begins mid-definition and ends truncated at `#defin`, so file boundaries and include guards are not visible here.

Important symbol groups:
- Clock-gating and soft override controls: `ICG_GL1A_CTRL`, `ICG_CHA_CTRL`, `GUS_ICG_CTRL`, `CGTT_PH_CLK_CTRL0..3`, `GFX_ICG_GL2C_CTRL`, `GFX_ICG_GL2C_CTRL1`, `ICG_LDS_CLK_CTRL`, `ICG_CHC_CLK_CTRL`, `ICG_CHCG_CLK_CTRL`.
- Hypervisor / SR-IOV-facing GC controls: `RLC_GPU_IOV_*`, `RLC_SDMA*_STATUS`, `RLC_SDMA*_BUSY_STATUS`, VF doorbell status/set/clear/mask, scheduler fields, interrupt force/disable/status, scratch, firmware/microcode address/data, semaphores, VM busy state.
- GRBM targeting/remap: `GRBM_GFX_INDEX_SR_*`, `GRBM_GFX_CNTL_SR_*`, `GRBM_SE_REMAP_CNTL`, plus pipe/channel steering registers such as `GL2_PIPE_STEER_0..3`, `GL1_PIPE_STEER`, and `CH_PIPE_STEER`.
- User-visible disable/redundancy configuration: `GC_USER_SHADER_ARRAY_CONFIG`, `GC_USER_PRIM_CONFIG`, `GC_USER_SA_UNIT_DISABLE`, `GC_USER_RB_REDUNDANCY`, `GC_USER_RB_BACKEND_DISABLE`, `GC_USER_RMI_REDUNDANCY`, `CGTS_USER_TCC_DISABLE`, `GC_USER_SHADER_RATE_CONFIG`.
- PSP/security-related controls: CP indexed data-memory access registers, `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, GRBM CAM remap fields, and `RLC_FWL_FIRST_VIOL_ADDR`.
- GFX IMU interface: `GFX_IMU_C2PMSG_0..47`, message flags/access controls, RLC message registers/status, SOC request registers, VF control, telemetry, scratch registers, GTS offsets, interrupt controller mask/level/edge/priority/status, IH metadata, clock/reset/isolation/fence/core-control fields, and timer blocks.
- CAC/performance/power tables: `GC_CAC_ID`, `GC_CAC_CNTL`, many `GC_CAC_ACC_*` accumulator registers, release/stall/power-break LUT definitions, fixed-pattern perf counters, and partial `HW_LUT_UPDATE_STATUS`.

Dependencies are implicit: this header provides masks/shifts only, so users need matching register-address definitions from the GC 11.0.0 register headers and AMDGPU MMIO helper macros/functions elsewhere. No functions, structs, types, or runtime logic are defined in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware-description source. Driver code can combine these masks with register reads/writes to configure clock gating, firmware/RLC/IMU communication, virtualization state, interrupt routing, shader-array/resource disablement, and performance/telemetry counters for AMD GC 11.0.0 hardware.

Risks:
- Incorrect mask/shift values can silently program wrong hardware bits.
- Many fields are full-register `0xFFFFFFFFL`; callers must know whether writes are safe or read-only/status-only.
- Several registers expose debug, secure, VF, firmware, reset, and interrupt controls; misuse can affect isolation, power management, or device liveness.
- Reserved masks are defined but should generally be preserved unless hardware documentation says otherwise.
- Because this is a partial chunk, do not assume include guards, address constants, or adjacent definitions from the full file.

Study notes: treat the file as generated register metadata, not hand-authored logic. When tracing usage, search for the register base names without `__SHIFT`/`_MASK`, then inspect whether callers use read-modify-write helpers that preserve reserved bits. For virtualization and reset paths, pay special attention to `RLC_GPU_IOV_*`, `GFX_IMU_*RESET*`, `GFX_IMU_*INT*`, and PSP debug/CAM fields.

### Chunk 17: `chunk-91db339c0fb8-00017-of-00017`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

Partial-view notes for the tail of a generated register bitfield header for AMD GC 11.0.0. This chunk is pure preprocessor data: `#define` constants for register field `__SHIFT` and `__MASK` values, grouped by hardware address block. Its purpose is to let low-level driver code encode/decode MMIO register fields without hardcoding literals.

- **Important visible blocks**
  - `HW_LUT_UPDATE_STATUS`: completion/error bits for LUT table updates, including per-table `DONE`, `ERROR`, and `ERROR_STEP`.
  - `secacind`: `SE_CAC_ID` and `SE_CAC_CNTL` expose a compact block/signal selector plus CAC threshold programming.
  - `grtavfsind`: very large AVFS/RTAVFS block. Visible fields cover:
    - zone start/stop counts (`RTAVFS_REG0`-`RTAVFS_REG4`)
    - per-zone enables and voltage/frequency points (`REG5`-`REG19`)
    - per-zone CPO averaging divisors and intercepts (`REG20`-`REG31`)
    - FSM timing/state controls (`REG32`-`REG42`, `REG193`)
    - PI controller tuning and limits (`REG43`-`REG48`)
    - PSM/AVFS enablement and VDD/VREG measurement controls (`REG49`-`REG53`, `REG51`)
    - large arrays of CPO start/stop counters (`REG54`-`REG117`) and ripple-count readbacks (`REG122`-`REG185`)
    - status/override/debug fields (`REG121`, `REG186`-`REG194`)
  - `sqind`: shader queue / wave debug state, including wave mode, status, trap state, GPR/LDS allocation, program counter, HW IDs, scheduler mode, temp registers, and exec masks.

- **Symbol pattern**
  - Every field is represented as paired macros like `FOO__BAR__SHIFT` and `FOO__BAR_MASK`.
  - Array-like hardware layouts are flattened into numbered register names (`RTAVFS_REG54`...`RTAVFS_REG117`), which suggests consumers index by register offset elsewhere rather than via C arrays here.
  - Reserved bits are explicitly modeled (`RESERVED_MASK`), useful for preserving unknown bits during read-modify-write sequences.

- **Dependencies / integration role**
  - This header has no code-level dependencies in the chunk beyond the enclosing include guard terminator `#endif`.
  - Its integration role is ABI-adjacent: other DRM/AMDGPU register access helpers will include it to construct field values, parse status, and keep hardware programming aligned with the ASIC spec.
  - The `sqind` definitions are especially relevant to debugger, trap-handling, and wave-inspection code; the `grtavfsind` definitions are relevant to power/voltage/frequency management firmware-driver coordination.

- **Risks**
  - Misusing `MASK` without applying the paired `SHIFT` will silently program wrong hardware bits.
  - Repeated generic names like `RESERVED__SHIFT`/`RESERVED_MASK` exist under many register prefixes; code must always use fully qualified macro names.
  - The long numbered RTAVFS ranges are error-prone for manual maintenance or review; off-by-one register selection would be hard to spot.
  - Since this is data-only and likely generated, manual edits would be risky unless regenerated from the authoritative register description.

- **Study notes**
  - Read these macros as a hardware schema, not business logic.
  - For understanding consumers, track patterns like `(value & MASK) >> SHIFT` and `(field << SHIFT) & MASK`.
  - The RTAVFS block appears to describe an adaptive voltage/frequency control pipeline: zone definitions, CPO counters, PI tuning, FSM sequencing, and status/error reporting.
  - The `sqind` block is a useful map of per-wave machine state: mode bits, traps, allocators, PC, execution mask, and hardware placement identifiers.
