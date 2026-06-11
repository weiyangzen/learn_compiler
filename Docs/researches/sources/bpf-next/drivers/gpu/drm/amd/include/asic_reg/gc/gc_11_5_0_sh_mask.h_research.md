# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`
Chunk count: 15

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00001-of-00015_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00002-of-00015_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00003-of-00015_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00004-of-00015_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00005-of-00015_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00006-of-00015_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00007-of-00015_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00008-of-00015_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00009-of-00015_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00010-of-00015_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00011-of-00015_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00012-of-00015_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00013-of-00015_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00014-of-00015_research.md` |
| 15 | 3670016-3823817 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h/chunk-abc795fbfe3f-00015-of-00015_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-abc795fbfe3f-00001-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

Partial view of an AMDGPU ASIC register bitfield header for the GC 11.5.0 generation. This chunk is entirely preprocessor definitions: register field shift constants and bit masks, mainly for `SDMA0` register blocks. It has an include guard `_gc_11_5_0_SH_MASK_HEADER` and AMD’s permissive MIT-style license header.

Purpose: provide symbolic bit positions and masks for programming or decoding SDMA0 hardware registers. Consumers can compose register values with `*_SHIFT` and `*_MASK` macros instead of hard-coded numeric bit operations.

Important visible register groups include:

- `gc_sdma0_sdma0dec`: public SDMA0 decode/control/status space.
- Global SDMA controls: `SDMA0_CNTL`, `SDMA0_POWER_CNTL`, `SDMA0_FREEZE`, `SDMA0_WATCHDOG_CNTL`, `SDMA0_ATOMIC_CNTL`.
- Status/debug registers: `SDMA0_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, `STATUS6_REG`, `CLOCK_GATING_STATUS`, `FED_STATUS`.
- Addressing and tiling configuration: `SDMA0_GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `TILING_CONFIG`, `HASH`, `PHYSICAL_ADDR_LO/HI`.
- VM/UTCL1/XNACK handling: `SDMA0_UTCL1_CNTL`, `UTCL1_PAGE`, read/write status registers, invalidation registers, and read/write XNACK fault registers.
- Queue programming for `SDMA0_QUEUE0` through `SDMA0_QUEUE7`: repeated ring-buffer, indirect-buffer, doorbell, context status, scheduling, preemption, AQL, write-pointer polling, CSA address, and mid-command state/data fields.
- `gc_sdma0_sdma0hypdec`: hypervisor/virtualization-facing definitions start near the end, including `SDMA0_UCODE_ADDR/DATA`, broadcast ucode registers, VM context address, active function ID, virtual reset request, and VM control. The chunk cuts off during `SDMA0_F32_CNTL`.

Dependencies are implicit C preprocessor consumers only. The file declares no functions, types, includes, or inline helpers. It likely pairs with a corresponding register-offset header, but that is not visible here and should not be assumed beyond the naming convention.

Integration role: this is low-level ABI/binary-tooling-relevant hardware interface data. Driver code that reads, writes, dumps, or validates SDMA0 registers depends on exact mask/shift values matching the hardware specification. The repeated queue definitions encode a hardware layout pattern for eight queues, with mostly identical fields across queue instances.

Risks and gotchas:

- Values are hardware contracts; incorrect masks or shifts can silently corrupt register programming.
- Many fields use full-width or high-bit masks such as `0x80000000L`; consumers should use unsigned-width-safe operations to avoid signed promotion surprises.
- Several reserved fields are defined with masks. Writing reserved bits is generally risky unless the hardware programming sequence explicitly requires preserving or setting them.
- Address fields often start at bit `0x2` or `0x5`, reflecting alignment requirements; callers must shift or mask addresses correctly.
- This is a partial chunk; the end of `SDMA0_F32_CNTL` and any later register blocks are not visible.

Study notes: read this file as generated register metadata, not hand-written logic. Useful landmarks are the transition from global SDMA0 engine registers to queue-specific replicated blocks, then to hypervisor decode registers. For analysis, group symbols by register prefix and look for matching `__SHIFT`/`_MASK` pairs; missing field semantics must come from hardware documentation or visible driver use sites, not from this header alone.

### Chunk 2: `chunk-abc795fbfe3f-00002-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 11.5.0. It defines `*_SHIFT` and `*_MASK` macros for register fields across several graphics-core address blocks. There is no executable logic here; the file is consumed by driver code that needs stable symbolic names for MMIO/register programming, polling, diagnostics, reset paths, and performance/debug counter setup.

Important visible areas:

- `gc_sdma0_*`: SDMA0 F32 control, performance counter selectors/config/results, SDMA0 clock/power overrides.
- `gc_grbmdec`: global graphics register bus manager status/control/error/reset macros, including `GRBM_STATUS`, `GRBM_STATUS2`, `GRBM_STATUS3`, `GRBM_SOFT_RESET`, read/write error decode fields, scratch registers, fence ranges, interrupt controls, and power request controls.
- `gc_cpdec`: command processor debug/status/busy/stall fields for CPC/CPF/CP, ring pointers, queue thresholds, command index/data, ROQ/STQ/MEQ status, instruction pointer dumps, and interrupt debug bits.
- `gc_padec`: primitive assembly/geometry front-end controls, UTCL1 status/control, shader-array disable/configuration, rate control, pipeline control, PA clip/setup status, and FIFO depth fields.
- `gc_sqdec`: shader queue/cache/LDS configuration, SQ/SQC/SP controls, watchpoint registers, indirect index/data access, wave commands, interrupt masking, and clock-gating overrides.
- `gc_shsdec`: shader export/SPI/SX controls, wave lifetime limits/status, active wave counters, trap screen base/mask fields, crawler configuration, and export buffer sizing.
- `gc_tpdec`: texture data/address unit controls/status, scratch registers, anisotropy/determinism/filtering controls, power controls, and TA/TD busy flags.
- `gc_gdsdec`: global data share configuration/status, protection fault decode, VM fault decode, and EDC counters.
- `gc_rbdec`: begins depth-buffer debug register fields; the chunk ends mid-definition.

The naming convention is mechanically regular: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the masked value in the 32-bit register. Multi-bit fields appear as contiguous masks, while single-bit status/control flags use one-bit masks. Constants use `L` suffixes and are intended for C preprocessor use in low-level kernel code.

Dependencies are implicit rather than expressed in this chunk. Other AMDGPU source files likely include this header together with matching register offset headers for GC 11.5.0, then combine these masks/shifts with register read/write helpers. This file depends on hardware documentation or generator input being correct; driver correctness depends on exact bit positions.

Integration role: this is ABI/binary-tooling-relevant hardware interface metadata. It is part of the contract between the Linux AMDGPU driver and GC 11.5.0 ASIC registers. Consumers can poll busy bits, decode fault/status registers, program clock-gating/debug/performance behavior, reset units, and compose register values without hard-coded magic numbers.

Risks and cautions:

- Any wrong shift/mask silently corrupts register programming or status interpretation.
- Reserved/unused fields are still named in several places; driver code should avoid writing arbitrary values unless hardware documentation requires it.
- Many registers are debug, reset, clock-gating, or performance related; accidental writes can hang graphics, break power behavior, or interfere with profiling.
- Some masks cover high bits such as `0x80000000L`; call sites should use unsigned-width-safe operations to avoid signedness surprises.
- This chunk is partial: it starts inside an existing definition and ends inside `DB_DEBUG`, so include guards, register offsets, and surrounding context are not visible here.

Study notes: read this file alongside the matching `gc_11_5_0_offset.h` or equivalent offset header, then trace call sites that use `REG_SET_FIELD`, `REG_GET_FIELD`, or AMDGPU register helpers. The most useful clusters for driver bring-up/debug are `GRBM_STATUS*`, `GRBM_SOFT_RESET`, `CP_*_STATUS/BUSY/STALL`, `SQ_CMD`, `SQ_WATCH*`, `GDS_*_FAULT`, and SDMA performance counter fields.

### Chunk 3: `chunk-abc795fbfe3f-00003-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

Partial generated-style hardware register mask header for AMD GC 11.5.0 GPU blocks. This chunk defines C preprocessor constants for bitfield shifts and masks, mostly in the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. It contains no executable logic, types, functions, or includes in the visible portion.

Purpose: provide register-field metadata used by AMD DRM driver code to compose, decode, or patch 32-bit register values for graphics-core hardware. The visible chunk covers depth buffer/debug controls, color buffer/backend controls, graphics bus/address configuration, GCEA arbitration and memory fabric controls, SPI throttling, and RMI/UTCL1 status/control fields.

Important symbol families:
- `DB_DEBUG2` through `DB_DEBUG7`, `DB_EXCEPTION_CONTROL`, `DB_*STUTTER_CONTROL`, `DB_FIFO_DEPTH*`, `DB_WATERMARKS`, `DB_LAST_OF_BURST_CONFIG`: depth buffer debug, cache, FIFO, watermark, panic/exception, and burst behavior fields.
- `CC_RB_*`, `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_GPU_ID`: render backend redundancy/disablement, backend mapping, GPU address topology, and GPU ID fields.
- `CB_HW_CONTROL*`, `CB_DCC_CONFIG*`, `CB_HW_MEM_ARBITER_{RD,WR}`, `CB_CACHE_EVICT_POINTS`: color buffer behavior, DCC/cache settings, blend and hazard controls, memory arbitration, and eviction thresholds.
- `GCEA_*`: extensive register fields for `gc_gceadec`, `gc_gceadec2`, and `gc_gceadec3` address blocks, covering DRAM/IO client-to-group maps, group-to-VC maps, lazy accumulation, CAM controls, priority/urgency/quantum coefficients, SDP arbitration, credits, reserves, MAM controls, EDC counters, probe/error status, and request control.
- `SPI_PQEV_CTRL`, `SPI_EXP_THROTTLE_CTRL`: SPI queue/event scanning and export throttling configuration.
- `RMI_*`: RMI general control/status, subblock FIFO/status counters, crossbar config, probe pop logic, XNACK/UTCL1 controls, and demux control.

Dependencies and integration role: downstream code can include this header alongside matching register-address headers to avoid hard-coded bit positions. These macros are ABI/binary-tooling relevant because the numeric masks must match hardware register layouts exactly; generated names encode hardware block, register, and field identity.

Risks:
- Values are literal hardware contracts; an incorrect mask or shift can silently corrupt unrelated register fields.
- Some visible masks use high bits such as `0x80000000L`; consumers should use unsigned-width-safe operations when composing values.
- Several fields are named `RESERVED`, `SPARE`, or debug-disable controls. Driver code should avoid changing them unless backed by hardware documentation or known workarounds.
- The chunk begins and ends mid-file, so include guards, license, helper macros, and adjacent register definitions are not visible here.

Study notes:
- Treat each register as a 32-bit field map: use `FIELD_MASK` to clear/isolate bits and `FIELD__SHIFT` to position values.
- Repeated patterns show hardware symmetry: read/write versions, DRAM/IO versions, group0-3 coefficients, VC0-7 reserve fields, and CID0-31 maps.
- Address-block comments such as `gc_gceadec`, `gc_gceadec2`, `gc_gceadec3`, `gc_spipdec2`, and `gc_rmi_rmidec` are useful landmarks for mapping these macros back to hardware functional units.

### Chunk 4: `chunk-abc795fbfe3f-00004-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a hardware register bitfield mask/shift header for AMD GC 11.5.0 shader/graphics-core blocks. It contains only preprocessor constants: each register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, intended for composing, extracting, or testing MMIO register values in AMDGPU driver code.

Important visible register groups include:

- `RMI_*`: RMI/UTCL1 controls, scoreboard status, xbar arbitration, clock control, spare bits, client-ID maps, fault/retry/PRT status, and redundancy controls.
- `GCR_PIO_*`: PIO control/data fields for GCR register access, including done/ready/tag bits.
- `UTCL1_*`: L1 translation cache bypass, forced invalidation, page-size fields, hash selection, access logging, and busy/XNACK status.
- `GCMC_VM_*` and `GCMC_SHARED_*`: VM aperture, framebuffer, DRAM, MMIO, virtualization reset/function-ID, cacheable/local system memory, and local framebuffer controls.
- `GCVM_L2_*`: VM L2 cache control, invalidation, fault handling, parity, identity aperture, throttling, cache dump, bank selection, and credit safety fields.
- `GC_ATC_L2_*`: ATC L2 translation/cache controls, cache data layout, status/parity info, clock gating, memory power, and SDP port clock-enable fields.
- `GCL2TLB_*` / `GCUTC_*`: L2 TLB status and GPUVA/VMID translation assist request/response encoding.
- `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`: repeated per-context VM enable, page-table depth/block size, retry behavior, and protection-fault interrupt/default controls.
- `GCVM_INVALIDATE_ENG*`: repeated invalidation engine semaphore, request, acknowledge, and address range fields for engines `0` through at least `17` in this chunk.

Dependencies are implicit: this header depends on C preprocessing and is normally consumed by AMDGPU register access helpers/macros elsewhere. The constants use `L`-suffixed 32-bit masks, so consuming code must apply appropriate casts when combining with wider register values.

Integration role: this file is an ABI-like hardware contract between driver code and GC 11.5.0 register layout. Other driver code can use these definitions to set individual fields without hardcoding numeric bit positions. The `addressBlock:` comments partition definitions by hardware decode block and are useful for locating the functional area of a register.

Risks and maintenance notes:

- The chunk begins mid-definition, so earlier context is unavailable; do not assume the first visible line is syntactically complete.
- Repeated blocks such as `GCVM_CONTEXTn_CNTL`, `GCVM_INVALIDATE_ENGn_REQ`, and `GCVM_INVALIDATE_ENGn_ACK` are highly mechanical. Copy/paste or generator errors would be hard to spot manually.
- Several masks span high bits, including `0x80000000L`; signedness-sensitive code should avoid treating these as signed longs.
- Reserved/spare fields are exposed as masks. Driver code should be cautious about writing them unless hardware documentation explicitly permits it.
- Fault-control fields such as `CRASH_ON_NO_RETRY_FAULT`, `CRASH_ON_RETRY_FAULT`, protection-fault enable bits, retry bits, and invalidation fields directly affect VM fault behavior and GPU stability.

Study notes: read this file as generated register metadata, not algorithmic code. The naming convention is the main structure: `REGISTER__FIELD__SHIFT` gives the low bit, while `REGISTER__FIELD_MASK` gives the occupied bit range. To set a field, callers typically mask/shift values into the register; to decode status, mask then shift down. The address-block comments provide the best conceptual map of the graphics VM, ATC/TLB, UTCL1, and RMI subsystems visible in this chunk.

### Chunk 5: `chunk-abc795fbfe3f-00005-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the GC 11.5.0 graphics core. It defines `#define` constants for register field shifts and masks, not executable logic. The visible section covers GCVM address/range programming, VM/L2/ATC/TLB performance counters, shader-stage program resources, compute dispatch state, and command processor ring/interrupt/control fields.

Important symbol families:

- `GCVM_INVALIDATE_ENG*_ADDR_RANGE_*`: logical page address range fields for invalidation engines 7-17, with low registers splitting `S_BIT` and lower address bits and high registers carrying upper 5 bits.
- `GCVM_CONTEXT*_PAGE_TABLE_{BASE,START,END}_ADDR_*`: per-context page table base/start/end logical page fields for contexts 0-15.
- `GCVM_L2*_PTE_CACHE_FRAGMENT_SIZES`: fragment-size and bank-select fields for global and per-context L2 PTE cache sizing.
- `GCVML2_*`, `GCMC_VM_L2_*`, `GCUTCL2_*`, `GC_ATC_L2_*`, `GCL2TLB_*`: performance counter select/config/result fields, including enable, clear, mode, compare, and result selection masks.
- `GCVM_PCIE_ATS_CNTL`, `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, `GCUTC_*`: ATS/IOMMU/translation fault control fields.
- `SPI_SHADER_*_{PS,GS,HS,ESGS,LSHS}`: shader program address, resource, checksum, user data, request control, accumulator, meshlet, and stage-specific configuration masks.
- `COMPUTE_*`: compute dispatch dimensions, program addresses/resources, VMID, CU/thread-management masks, relaunch state, user data, request control, and dispatch tunnel/end fields.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor CU masks, ring buffer control/base/read/write pointers, VMID mapping, doorbell ranges, interrupt enable/status, UTCL1 error/control, power, priority, ECC, and fatal-error fields.

Dependencies are purely preprocessor-level: users include this header to build register values with matching shift/mask constants. The header depends on companion register-address headers or driver code to provide actual MMIO register offsets and read/write helpers. This file itself defines no types, functions, enums, or include guards in the visible chunk.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can compose register writes by shifting values according to `__SHIFT` and masking with `__MASK`, ensuring the bit layout used by AMDGPU matches GC 11.5.0 hardware. The repeated per-context, per-stage, and per-ring definitions suggest it supports both graphics and compute setup paths, GPU VM management, performance counter programming, interrupt handling, and queue/ring initialization.

Risks:

- Constants must exactly match hardware documentation; a wrong mask or shift can silently program invalid MMIO state.
- Many fields are repeated with small naming differences, so copy/paste mistakes are hard to detect manually.
- Some registers expose privileged behavior: VM bypass, IOMMU enable, PTE permission ignore, interrupt control, ring execution, doorbell ranges, and fatal-error handling.
- Widths vary significantly: some high address fields are only `0xFF`, `0xFFFF`, 4 bits, or 5 bits, so callers must not assume full 64-bit high halves.
- Mask literals use `L`; consumers should avoid signed-width surprises and use the project’s established register macros/types.

Study notes: treat this file as generated hardware metadata, not hand-authored policy. To understand actual behavior, search for call sites using specific families such as `COMPUTE_PGM_RSRC1__`, `SPI_SHADER_PGM_RSRC2_PS__`, `CP_RB_CNTL__`, or `GCVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32__`. The most useful reading path is to pair this mask header with the corresponding register-offset header and then inspect AMDGPU setup code that writes those registers.

### Chunk 6: `chunk-abc795fbfe3f-00006-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMD GPU register field mask header for GC 11.5.0. It defines C preprocessor constants for bit shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion is entirely register metadata: no functions, structs, includes, or executable logic appear here.

Purpose: provide symbolic bitfield definitions for low-level driver code that reads, writes, or composes GPU register values. The chunk covers command processor, queue, interrupt, debug, context-save, doorbell, DMA watchpoint, shader processor interface, compute HQD, TCP watch, and GDS VMID allocation fields.

Important visible register groups:

- CP/CPC/CPF/CPG control and status: `CP_CPC_DEBUG`, `CP_PQ_WPTR_POLL_CNTL`, `CP_GFX_QUEUE_INDEX`, `CP_CONTEXT_CNTL`, `CP_SD_CNTL`, `CP_SOFT_RESET_CNTL`, `CPF_GCR_CNTL`.
- Interrupt enables/status for ME1/ME2 pipes and CPC: `CP_ME{1,2}_PIPE{0..3}_INT_CNTL`, matching `_INT_STATUS`, plus `CPC_INT_CNTL` and `CPC_INT_STATUS`.
- ECC/EDC handling: `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`, `CP_MEC{1,2}_F32_INT_DIS`, `CP_HQD_ERROR`.
- Queue and ring state: `CP_GFX_HQD_*`, `CP_HQD_*`, `CP_RB_*`, `CP_HQD_PQ_*`, `CP_HQD_IB_*`, `CP_HQD_EOP_*`.
- Doorbell and write-pointer plumbing: `CP_RB_DOORBELL_CONTROL`, `CP_RB_DOORBELL_CLEAR`, `CP_HQD_PQ_DOORBELL_CONTROL`, `CP_PQ_STATUS`.
- Context save/suspend/preempt: `CPC_SUSPEND_*`, `CP_SUSPEND_*`, `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, `CP_HQD_CTX_SAVE_*`, `CP_HQD_SUSPEND_*`.
- Debug/watchpoint support: `CP_DMA_WATCH{0..3}_*`, `CP_DMA_WATCH_STAT*`, `TCP_WATCH{0..3}_*`.
- Shader/dispatch arbitration: `SPI_ARB_PRIORITY`, `SPI_ARB_CYCLES_*`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_GDBG_PER_VMID_CNTL`, `SPI_COMPUTE_WF_CTX_SAVE`.
- GDS partitioning: repeated `GDS_VMID{0..15}_BASE`, `GDS_VMID{0..15}_SIZE`, `GDS_GWS_VMID{0..15}`, and beginning of `GDS_OA_VMID*`.

Dependencies are implicit C preprocessor usage only. The constants are intended to be consumed by register access helpers elsewhere; this chunk does not define those helpers. Field composition likely depends on applying masks after shifting values into place, but no helper macro is visible here.

Integration role: this header is hardware ABI-adjacent. These numeric constants encode the register layout contract between the AMDGPU DRM driver and GC 11.5.0 hardware/firmware. Driver code using these names can avoid hard-coded bit positions when configuring queues, interrupts, VMIDs, doorbells, context save areas, and debug/watch facilities.

Risks and cautions:

- This is partial: the chunk starts mid-entry at `ECC_FIRSTOCCURRENCE_RING1`, so surrounding register comments or guard context are not visible.
- Many register families are repeated with near-identical layouts across ME, pipe, watchpoint, VMID, or queue index; copy/paste edits would be high risk.
- Some fields include reserved or unused masks; writing those bits without hardware guidance can be unsafe.
- Address fields often start at aligned bit positions such as `0x2`, `0x3`, `0x6`, `0x7`, or `0xc`, meaning callers must pass appropriately aligned addresses.
- Several masks use high bits such as `0x80000000L`; consumers must avoid signedness surprises when combining values in C.
- Similar names can refer to distinct blocks, e.g. `CP_GFX_HQD_*` vs `CP_HQD_*`, and `CP_HQD_HQ_STATUS0` appears in compute-HQD context with a different field set than the earlier GFX HQ status naming.

Study notes: read this file as a register schema, not hand-written logic. The useful unit is a register block plus its fields. For driver work, map each runtime operation to the register family it touches: queue setup uses HQD/PQ/IB/EOP fields, interrupt setup uses `_INT_CNTL`, fault reporting uses `_ERROR` and `UTCL1_STATUS`, and resource partitioning uses VMID/GDS fields.

### Chunk 7: `chunk-abc795fbfe3f-00007-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield mask header for GC 11.5.0 shader/graphics blocks. It contains only preprocessor constants: `__SHIFT` values and corresponding `_MASK` values for fields inside 32-bit GPU registers. There are no functions, types, conditionals, includes, or executable logic in the visible slice.

Important visible register groups:

- GDS/GWS controls: `GDS_OA_VMID4` through `GDS_OA_VMID15`, `GDS_GWS_RESET0/1`, `GDS_GWS_RESOURCE_RESET`, `GDS_COMPUTE_MAX_WAVE_ID`, `GDS_OA_RESET_MASK`, `GDS_OA_RESET`, context-switch counters/status, and `GDS_MEMORY_CLEAN`.
- RAS signature registers under `addressBlock: gc_rasdec`: `RAS_SIGNATURE_CONTROL`, `RAS_SIGNATURE_MASK`, and multiple `RAS_*_SIGNATURE*` full-width signature fields.
- Graphics/depth/color context registers under `addressBlock: gc_gfxdec0`: DB depth/stencil/render controls, PA scissor/viewport/raster registers, CB target/shader/blend/cache/compression controls, SPI pixel shader input controls, and VRS feedback/rate registers.
- Repeated indexed register families are visible for viewports `0..15`, clip rects `0..3`, PS inputs at least `0..30`, and GWS resources `0..63`.

Dependencies and integration role: this header is meant to be included by AMDGPU driver code that programs or decodes GC 11.5.0 registers. Other source files likely combine these masks with register addresses from companion headers and use shifts/masks when constructing command packets, programming hardware state, dumping registers, or validating fields. The constants encode ABI-relevant hardware layout: changing a mask or shift changes the actual bits written to GPU registers.

Risks:

- The file is mechanical and high volume; manual edits are error-prone. A wrong mask/shift can silently program the wrong hardware bit.
- The chunk starts mid-definition and ends mid-definition at `SPI_PS_INPUT_CNTL_30__OFFSET__SHIFT`, so this is not a complete file view.
- Many fields are repeated with near-identical layouts. Copy/paste drift is a real maintenance risk, especially around exceptions: `SPI_PS_INPUT_CNTL_0..19` include `PT_SPRITE_TEX` fields, while `20..29` in the visible chunk omit those fields.
- Masks use `L` suffix constants such as `0x80000000L`; consumers should avoid signedness assumptions and generally operate on fixed-width unsigned values.

Study notes: read this as a hardware contract, not hand-authored business logic. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Full-width fields such as `*_BASE_256B_MASK`, blend colors, viewport scale/offset, and RAS signatures are raw 32-bit payloads. Multi-field registers like `DB_Z_INFO`, `DB_RENDER_OVERRIDE`, `PA_SC_RASTER_CONFIG`, and `SPI_PS_INPUT_CNTL_*` are the important ones to cross-reference when studying how higher-level driver state is packed into register writes.

### Chunk 8: `chunk-abc795fbfe3f-00008-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for GC 11.5.0 shader/graphics registers. It defines only C preprocessor constants: `__SHIFT` positions and `__MASK` values for packing/unpacking 32-bit hardware register fields. There are no functions, types, includes, or runtime logic visible.

Important register groups visible include pixel shader input/interpolation controls (`SPI_PS_INPUT_CNTL_30/31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`), shader export formats (`SPI_SHADER_*_FORMAT`), blend/downconvert controls (`SX_*`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`), draw/index/tessellation state (`VGT_DRAW_INITIATOR`, `VGT_DMA_*`, `VGT_SHADER_STAGES_EN`, `VGT_TF_PARAM`, `VGT_LS_HS_CONFIG`), depth/stencil and EQAA state (`DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`), primitive/raster/clip/scissor state (`PA_CL_*`, `PA_SU_*`, `PA_SC_*`), NGG/binning/VRS controls (`PA_CL_NGG_CNTL`, `GE_NGG_SUBGRP_CNTL`, `PA_SC_BINNER_CNTL_*`, `PA_CL_VRS_CNTL`), and color target state (`CB_COLOR0_*` through a truncated `CB_COLOR7_VIEW` entry).

The integration role is ABI-level: these constants are meant to be combined with register address definitions elsewhere and used by AMDGPU kernel code or packet-building code to program GPU context state. The names encode hardware blocks: `SPI` shader processor interpolator, `SX` shader export/blend, `CB` color buffer, `DB` depth buffer, `PA` primitive assembly/rasterization, `VGT` vertex grouper/tessellator, and `GE` geometry engine.

Risks are mainly correctness and drift risks. A single wrong mask or shift silently programs the wrong hardware bits. Several repeated families, especially `CB_BLENDn_CONTROL`, `SX_MRTn_BLEND_OPT`, and `CB_COLORn_*`, are copy-paste-like and easy to desynchronize. Reserved-field macros such as `DB_HTILE_SURFACE__RESERVED_FIELD_*` expose bit positions but do not document allowed values. The chunk starts mid-definition and ends with a truncated `CB_COLOR7_VIEW__MIP_LEVEL_MASK`, so the complete file must be consulted before relying on boundary symbols.

Study notes: treat this as generated hardware metadata, not hand-authored logic. When using a field, apply the mask after shifting and preserve unrelated bits in read-modify-write paths. Prefer existing kernel bitfield helpers if nearby code uses them, but verify they receive unshifted field values. For debugging register dumps, these macros define the decode map for many graphics pipeline states: shader inputs, blend state, depth behavior, rasterization mode, AA sample locations, binning, VRS, tessellation, and render-target descriptors.

### Chunk 9: `chunk-abc795fbfe3f-00009-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

**Purpose:** Partial generated AMD GPU register bitfield header for GC 11.5.0. This chunk defines `*_SHIFT` and `*_MASK` macros used to encode/decode 32-bit register fields for graphics, command processor, shader, cache, virtual memory, power, throttling, and performance-control blocks.

**Important symbols/configuration:**
- Color buffer fields: `CB_COLOR7_INFO`, `CB_COLOR7_ATTRIB`, `CB_COLOR7_FDCC_CONTROL`, `CB_COLOR*_BASE_EXT`, `CB_COLOR*_DCC_BASE_EXT`, `CB_COLOR*_ATTRIB2/3`.
- Command processor controls: `CP_MEC_CNTL`, `CP_ME_CNTL`, `CP_FETCHER_SOURCE`, `CP_HPD_*`.
- Graphics register broker: `GRBM_GFX_CNTL`, `GRBM_NOWHERE`.
- Primitive/scissor/binning controls: `PA_SC_VRS_SURFACE_CNTL`, `PA_SC_ENHANCE[_1..4]`, `PA_SC_BINNER_*`, `PA_SC_FIFO_SIZE`, `PA_SC_PACKER_WAVE_ID_CNTL`, `PA_PH_*`.
- Shader/SQ fields: `SQ_RUNTIME_CONFIG`, `SQ_DEBUG_STS_GLOBAL`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, trap address registers `SQ_SHADER_TBA_*` and `SQ_SHADER_TMA_*`.
- SPI/resource controls: `SPI_GDBG_*`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS`, and truncated `SPI_RESOURCE_RESERVE_CU_*`.
- Cache/TCP/GCR/UTCL1 controls: `TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL`, `TCP_CNTL2`, `UTCL1_CTRL_*`, `GCR_*`.
- Power/CAC/DIDT/throttle fields: `DIDT_EDC_*`, `GC_CAC_*`, `SE_CAC_*`, `GC_EDC_*`, `GC_THROTTLE_*`, `PCC_*`, `PWRBRK_*`.

**Dependencies:** No includes, functions, structs, or runtime code are visible in this chunk. The macros depend only on the C preprocessor and integer constant expressions. The `L` suffix makes masks long integer constants.

**Integration role:** Driver code can combine these masks and shifts with register read/write helpers to set individual hardware fields without hardcoding bit positions. The repeated per-instance forms, such as `CB_COLOR0_*` through `CB_COLOR7_*`, support programming multiple render targets or hardware instances with consistent field layouts.

**Risks:**
- This is ABI/hardware-interface-sensitive: incorrect masks or shifts can program reserved or control bits and cause GPU hangs, bad rendering, power throttling issues, or broken debugging state.
- Many masks cover reserved/spare fields, for example `RSVD`, `UNUSED`, and `SPARE_BITS`; callers should avoid writing these unless explicitly required by hardware documentation.
- Several control names imply halt/reset/stall/cache invalidation behavior (`*_RESET`, `*_HALT`, `*_STALL_*`, `TCP_INVALIDATE`, `GCR_CMD_STATUS`), so misuse can affect command processing or memory coherency.
- Chunk starts and ends mid-file; the opening line is truncated and `SPI_RESOURCE_RESERVE_CU_3` is incomplete, so this view is not sufficient to validate the whole header.

**Study notes:**
- Macro naming follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Field width can be derived from the mask; field placement from the shift.
- Address block comments group registers by hardware decoder scope: `gc_pfvf_*`, `gc_pfonly_*`, and `gc_pfonly2_*`.
- Full-width data registers commonly use shift `0x0` and mask `0xFFFFFFFFL`; narrow control fields often occupy single bits or compact packed ranges.

### Chunk 10: `chunk-abc795fbfe3f-00010-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

Partial generated-style AMD GPU register bitfield mask header for GC 11.5.0. This chunk contains only C preprocessor `#define`s for register field shifts and masks; there are no functions, types, includes, or visible include guards in this slice.

Purpose: provide canonical bit positions for programming or decoding GPU registers. The definitions follow the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Important visible groups:

- `SPI_RESOURCE_RESERVE_CU_3` through `SPI_RESOURCE_RESERVE_CU_15`: per-CU reserved resource fields for `VGPR`, `SGPR`, `LDS`, `WAVES`, and `BARRIERS`.
- `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15`: enable/type/queue masks for per-CU resource reservation.
- `gc_gfxudec` block: many command processor, DMA, scratch, fence, semaphore, indirect buffer, geometry, raster, GDS, and SPI control registers.
- `CP_DMA_*`: ME/PFP DMA source/destination/control/command fields, including VMID, TMZ, cache policy, volatile flags, and byte count.
- `CP_EOP_DONE_*`, `CP_APPEND_*`, `CP_WAIT_SEM_*`, `CP_SIG_SEM_*`: fence, event, append, and semaphore programming fields.
- `GE_*`, `VGT_*`, `PA_SC_*`: draw/geometry setup, primitive/index configuration, screen/trap state, VRS rate, and line stipple fields.
- `GDS_*`: global data share read/write, atomics, ordered append, streamout counters, and GWS resource fields.
- `SPI_CONFIG_CNTL*`, `SPI_WAVE_LIMIT_CNTL`, `SPI_GS_THROTTLE_CNTL*`, `SPI_ATTRIBUTE_RING_*`: shader processor/interpolator configuration and throttling fields.
- `gc_cprs64dec` block: RS64/MES/MEC/GFX command processor micro-engine registers, including instruction pointers, interrupt state, cache controls, doorbells, local apertures, scratch/general-purpose registers, and perf count controls.

Dependencies and integration role: this header is a low-level register-description companion, likely consumed alongside register address headers and AMDGPU helper macros that compose field values from masks/shifts. It is ABI/binary-tooling relevant because these constants encode hardware-visible bit layouts; debuggers, register dump decoders, firmware bring-up paths, and command submission code can depend on exact values.

Risks:

- The chunk starts and ends mid-file; visible context is incomplete.
- Masks are suffixed with `L`, so consumers should be careful about host `long` width/sign behavior when combining with wider values.
- Some field names preserve hardware/spec spelling, including apparent typos such as `SRC_VOLATLE`, `Z_PASS_ACITVE`, and `DISP_INDIRECT_ACTIVE`; do not “fix” names without checking generated sources and all users.
- Reserved/obsolete fields are explicitly represented, e.g. `reserved27`, `reserved31`, `OBSOLETE`, `UNUSED`; writes should preserve documented reserved-bit behavior.
- Address low fields often start at shift `0x2` or `0x3` with aligned masks, indicating required address alignment. Incorrect packing can silently target wrong memory/register locations.

Study notes: treat this file as generated register ABI data, not hand-authored logic. The useful way to read it is by register family: CP for command processor, GE/VGT/PA for draw pipeline setup, GDS for shared/global data operations, SPI/SQ for shader-side behavior, and MES/MEC/GFX_RS64 for micro-engine control.

### Chunk 11: `chunk-abc795fbfe3f-00011-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register field mask header for GC 11.5.0 shader/graphics-core registers. It provides C preprocessor constants for bit shifts and masks, not executable logic. The visible region is organized by hardware `addressBlock` comments and register comments, with each register field exposed as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important visible areas:

- `CP_GFX_RS64_*`: RS64 command processor/general-purpose state fields, including read/write selectors, stack pointers, data registers, instruction pointers, pending interrupt, DC aperture base/mask/control entries, and `CP_GFX_RS64_INTERRUPT1`.
- `gc_gl1dec`: GL1 arbitration, DRAM burst, GL1 cache control/status, UTCL0 controls/status/retry, and GL1C second-level controls.
- `gc_chdec`: channel/cache arbitration, burst control, client free delay, FGCG overrides, CHC control/status.
- `gc_gl2dec`: GL2 cache controls/status, address-match controls, writeback/invalidate status, compression/metadata controls, line-buffer counters, GL2A arbitration/disable/throttle controls.
- `gc_gl1hdec`: GL1H arbitration and burst control/status.
- `gc_perfddec`: many performance counter data registers, usually `_LO`/`_HI`, with full-width `0xFFFFFFFFL` masks.
- `gc_perfsdec`: performance counter select/control registers, including CP, CPF/CPG/CPC, GRBM, GE, PA, and SPI selection fields. The chunk ends mid-definition at `SPI_PERFCOUNTER0_SELECT__PERF_SEL1_MASK`.

Dependencies are implicit: consumers need matching register address headers and AMDGPU register access helpers/macros elsewhere. This file only defines field encodings; it does not define register offsets, read/write functions, types, or validation helpers.

Integration role: driver code can compose register values by shifting values according to `__SHIFT` and masking with `__MASK`, or decode readback/status values. The constants are ABI/binary-tooling-relevant because they describe hardware register layouts for GC 11.5.0; incorrect values can cause misprogrammed GPU cache, command processor, VM/TLB, or performance-monitor behavior.

Risks and notes:

- The chunk begins and ends inside the file, so include guards, licensing, neighboring defines, and the complete `SPI_PERFCOUNTER0_SELECT` block are not visible.
- Masks use `L` suffix constants; call sites should use appropriate unsigned-width handling to avoid sign/width surprises on unusual build targets.
- Many fields are full-width data/counter fields, while control registers pack multiple small bitfields; callers must clear masked bits before inserting new field values.
- Repeated aperture and perf-counter patterns suggest generated hardware definitions. Manual edits would be high risk; changes should come from the register-generation source, if available.
- Status fields such as `GL1C_STATUS`, `CHC_STATUS`, `GL2C_STATUS`, and UTCL fault/retry bits are useful study anchors for understanding GPU cache stalls, fault detection, and performance diagnostics.

### Chunk 12: `chunk-abc795fbfe3f-00012-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a hardware register bitfield header for AMD GC 11.5.0. It contains only C preprocessor `#define`s mapping register field names to bit shifts and masks. There are no functions, types, includes, conditionals, or executable logic visible.

Important symbol patterns:

- `*_SHIFT` defines the starting bit position of a register field.
- `*_MASK` defines the field mask, usually as a 32-bit hexadecimal constant with `L` suffix.
- Most performance counter select registers use repeated layouts:
  - `PERF_SEL` at shift `0x0`, mask `0x000003FFL`
  - optional `PERF_SEL1` at shift `0xa`, mask `0x000FFC00L`
  - optional `CNTR_MODE` at shift `0x14`, mask `0x00F00000L`
  - `PERF_MODE1` / `PERF_MODE` in the high nibbles.
- Shader queue counters `SQ_PERFCOUNTER0_SELECT` through `SQ_PERFCOUNTER15_SELECT` use a narrower `PERF_SEL_MASK` of `0x000001FFL` and include `SPM_MODE`.
- Thread trace registers define buffer base/size, control, token masks, write pointer, status, draw/marker counters, and dropped counter fields.
- RLC SPM/perfmon symbols cover ring base/size/pointers, mux select data, accumulation RAM/control/status, pause/status, clock counts, RSPM request/return paths, and perfmon controls.
- Later address blocks visible in the chunk include `gc_grtavfs_grtavfs_dec`, `gc_grtavfsdec`, `gc_cphypdec`, and `gc_rlcdec`.

Integration role: this header is meant to be consumed by AMD GPU driver code that programs MMIO/register fields. Callers combine these masks and shifts with register values to set performance counters, shader/thread tracing, RLC power/clock behavior, firmware/microcode address/data registers, doorbells, and power-gating controls.

Dependencies are implicit rather than explicit in this chunk: it depends on C preprocessing and on external code knowing the corresponding register addresses and access primitives. The visible file does not provide register offsets, read/write helpers, or validation.

Risks and study notes:

- These constants are hardware-contract data; a one-bit error can misprogram counters, tracing, clock/power state, firmware memory windows, or doorbells.
- Reserved-field masks are present in many registers. Driver code should avoid writing reserved bits unless the hardware spec requires it.
- Several register families look repetitive but not identical; copying layouts between blocks is risky. For example, some counters omit `PERF_SEL1`, some use `COUNTER_MODE` instead of `PERF_MODE`, and some `SELECT1` blocks order `PERF_MODE2`/`PERF_MODE3` differently.
- The chunk starts mid-definition and ends mid-register group, so file guards, earlier symbols, later symbols, and any generation metadata are not visible here.

### Chunk 13: `chunk-abc795fbfe3f-00013-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style bitfield definition header for AMD GC 11.5.0 GPU registers. It contains only preprocessor constants: per-register `__SHIFT` and `__MASK` macros used to pack/unpack 32-bit MMIO register fields. The visible portion spans multiple hardware address blocks, notably RLC control/state, PF/VF-facing RLC registers, and GFX power/clock-gating controls.

- **Purpose**
  - Encodes the hardware register contract for GC 11.5.0 at bit granularity.
  - Lets C code manipulate fields without hardcoding literals, especially for RLC firmware control, power gating, interrupt routing, doorbells, residency counters, UTCL1 fault/status reporting, and fine-grained clock-gating overrides.

- **Important symbols / configuration**
  - **RLC power-gating and status:** `RLC_DYN_PG_REQUEST`, `RLC_PG_DELAY`, `RLC_MAX_PG_WGP`, `RLC_AUTO_PG_CTRL`, `RLC_STATIC_PG_STATUS`, `RLC_GPM_STAT`.
  - **SERDES and SRM/GPM command path:** `RLC_SERDES_*`, `RLC_SRM_*`, `RLC_SRM_GPM_COMMAND`, `RLC_SRM_GPM_ABORT`.
  - **UTCL1 control and fault capture:** `RLC_GPM_UTCL1_CNTL_*`, `RLC_SPM_UTCL1_CNTL`, `RLC_UTCL1_STATUS*`, `RLC_*_UTCL1_ERROR_*`.
  - **Shader/profile telemetry:** `RLC_SPP_*` macros cover enable bits, stop/start conditions, SSF thresholds, profiling info, CAM access, PVT counters, stall/reset state.
  - **Doorbells / interrupt plumbing:** `RLC_RLCP_DOORBELL_*`, `RLC_XT_DOORBELL_*`, `RLC_CPAXI_DOORBELL_MON_*`, `RLC_GFX_IH_CLIENT_*`, `RLC_PACE_*`, `RLC_CP_EOF_INT*`, `RLC_SPARE_INT_*`.
  - **SMU/RLCV/IMU handshake and boot:** `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_SMU_MESSAGE*`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_*`, `RLC_IMU_BOOTLOAD_*`, `RLC_IMU_RESET_VECTOR`.
  - **Power/clock gating block (`gc_pwrdec`):** many `CGTT_*`, `GFX_ICG_*`, `SQ_*`, `ICG_*`, `TA_*`, `DB_CGTT_*` registers define per-block enable, delay, hysteresis, and override bits for graphics pipeline subunits.

- **Dependencies**
  - Compile-time dependency only: these macros need consumer code that reads/writes 32-bit registers and applies masks/shifts.
  - Practically coupled to matching register-offset definitions and to ASIC-specific driver code choosing the correct `gc_11_5_0` header.
  - No functions, structs, or runtime logic are present in this chunk.

- **Integration role**
  - Serves as low-level ABI/tooling data between driver code and the GPU’s register map.
  - Likely used by command submission, power management, interrupt handling, firmware/RLC coordination, and debug/telemetry code paths.
  - The visible `addressBlock` comments partition the register families and help higher-level code map features to hardware blocks.

- **Risks**
  - Hardware-version specificity is critical: using GC 11.5.0 masks against another ASIC revision can silently program wrong bits.
  - Many registers expose reserved fields; callers must preserve/clear them correctly.
  - Several registers are full-width `0xFFFFFFFFL` fields, so correctness depends entirely on using the right register name.
  - Handshake/status registers (`*_BUSY`, `*_ACK`, `*_RESPONSE`, `*_VALID`) imply sequencing requirements that are not documented here.
  - This is a partial chunk: the file begins mid-stream and ends mid-macro (`GFX_ICG_GL2A_CTRL__CLIENT0_OVERRIDE_MASK` onward is truncated), so it should not be treated as a complete register inventory.

- **Study notes**
  - Read this header by subsystem, not linearly: RLC power management, RLC/SMU messaging, interrupt/doorbell flow, then `gc_pwrdec` clock-gating controls.
  - Repeated naming patterns are meaningful: `__SHIFT` + `__MASK`, `_CTRL` vs `_STAT`, `_ADDR/_DATA`, `_LO/_HI`, `_LSB/_MSB`, `_ENABLE/_ACK/_OVERFLOW`.
  - The `gc_pwrdec` section is especially dense; it is effectively a catalog of manual clock-gating override knobs for many GFX sub-blocks.

### Chunk 14: `chunk-abc795fbfe3f-00014-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for GC 11.5.0. It defines C preprocessor constants for register field shifts and masks, mostly in `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pairs. The visible portion is data-only: no functions, structs, includes, or executable logic.

Important symbol groups include clock-gating controls such as `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `GFX_ICG_*`, `ICG_*`, and `RLC_CLK_CNTL`. These expose fields for `OFF_HYSTERESIS`, `ON_DELAY`, `MGLS_OVERRIDE`, `SOFT_STALL_OVERRIDE*`, and many per-block override bits. The masks are 32-bit register masks with `L` suffixes, often mapping one bit per field, with wider fields such as `OFF_HYSTERESIS_MASK 0x00000FF0L`.

The chunk transitions through several address blocks: `gc_hypdec`, `gc_pspdec`, `gc_gfx_imu_gfx_imudec`, `gc_gfx_imu_gfx_imu_pspdec`, and `gccacind`. These sections define virtualization/hypervisor-facing controls, PSP/debug remapping registers, GFX IMU mailbox/control/status registers, and CAC accumulator/performance-related registers. Notable register families include `GRBM_*_REMAP_CNTL`, `RLC_*`, `GFX_IMU_C2PMSG_*`, `GFX_IMU_PIC_INT_*`, `GFX_IMU_RLC_*`, `GC_CAC_ACC_*`, and stall/release lookup table registers.

Dependencies are implicit: consumers need matching register address definitions from companion ASIC register headers, plus helper macros or driver code that applies `MASK` and `SHIFT` values when reading/writing MMIO registers. This file itself has no visible include dependencies and does not define addresses, only fields.

Its integration role is ABI/binary-tooling relevant because these constants encode hardware register layouts. Driver code can use them to compose MMIO writes, decode status registers, configure clock gating, select GPU instances, manage IMU/RLC mailboxes, and interpret counters. Any mismatch between mask/shift values and silicon documentation can cause incorrect hardware programming.

Risks are typical for generated hardware headers: manual edits are dangerous, adjacent fields may be reserved or packed, and some masks intentionally cover broad ranges such as `0xFFFFFFFFL`, `0xFFFF8000L`, or reserved high bits. The chunk begins mid-definition and ends with an incomplete `FIXED_PATTERN_PERF_COUNTER_10__PERF_COUNTER_MASK`, so this is not a standalone parseable view.

Study notes: treat each comment like `//REGISTER_NAME` as the start of a field group. Validate field width by comparing mask and shift, not by name alone. Pay close attention to repeated register families where names differ only by index, such as `GFX_IMU_C2PMSG_0` through `47`, `GC_CAC_ACC_*`, and lookup-table groups.

### Chunk 15: `chunk-abc795fbfe3f-00015-of-00015`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is the tail of an AMDGPU ASIC register bitfield mask header for GC 11.5.0 shader/graphics-core hardware. It contains only C preprocessor constants, mapping hardware register fields to `__SHIFT` and `_MASK` values for use by low-level driver code when packing, unpacking, polling, or decoding MMIO/indirect register values.

Important symbol groups visible here:

- `HW_LUT_UPDATE_STATUS`: status bits for hardware LUT table update completion and error reporting across tables 1-5.
- `SE_CAC_ID`, `SE_CAC_CNTL`: `secacind` address block fields for CAC block/signal selection and threshold configuration.
- `RTAVFS_REG0` through `RTAVFS_REG194`: `grtavfsind` address block fields for RTAVFS control/status. These cover zone start/stop counters, zone enable masks, VF frequency/voltage pairs, guard-band/PI/binary-search voltage control, PSM measurement controls, CPO start/stop windows, CPO enable masks, ripple counters, target/current frequency overrides, FSM state/debug stop controls, and final readback values.
- `SQ_*`: `sqind` address block fields for shader queue debug and wave state inspection, including wave active/idle slots, mode/status/trap state, GPR/LDS allocation, instruction-buffer counters, program counter, hardware IDs, scheduler mode, TTMP registers, M0, and EXEC masks.
- The file ends with `#endif`, so this chunk is the closing portion of a larger guarded header.

Dependencies are implicit: this header does not include code or types in the visible chunk, but downstream AMDGPU register-access code depends on these names matching companion register-address headers and hardware documentation. The constants use `L`-suffixed 32-bit-looking masks such as `0xFFFFFFFFL`; call sites must combine them with unsigned-width-safe helpers or casts where needed.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. These definitions encode exact register layouts for GC 11.5.0, so they are part of the contract between the DRM AMD driver and the GPU. Debug, power/voltage management, shader wave inspection, and firmware/RLC coordination code may use these masks to avoid hard-coded bit arithmetic.

Risks and study notes:

- Treat values as generated/spec-derived data; hand edits are high risk because one bad shift or mask silently corrupts hardware programming.
- Many `RTAVFS_REG54`-`RTAVFS_REG117` and `RTAVFS_REG122`-`RTAVFS_REG185` entries are repetitive indexed CPO start/stop and ripple-counter layouts. Reviewers should verify generated ranges rather than inspect each line manually.
- Several fields are marked `RESERVED`; driver code should generally preserve reserved bits unless hardware programming guidance says otherwise.
- Field width is inferred from masks, not names. Example: `RTAVFS_REG44__RTAVFSV1_MASK` is 10 bits, while `RTAVFS_REG43__RTAVFSKP*`/`KI*` are 4-bit fields.
- SQ wave fields are diagnostic/debug-sensitive: status, trap, PC, EXEC, TTMP, and allocation masks are useful for wave state dumping but can be architecture-specific and should not be reused across GC versions without matching headers.
