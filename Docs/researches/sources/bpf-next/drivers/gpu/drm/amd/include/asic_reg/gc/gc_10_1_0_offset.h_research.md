# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h/chunk-7229f798e6ef-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h/chunk-7229f798e6ef-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h/chunk-7229f798e6ef-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h/chunk-7229f798e6ef-00004-of-00005_research.md` |
| 5 | 1048576-1199658 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h/chunk-7229f798e6ef-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7229f798e6ef-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for the GC 10.1.0 graphics IP block. It contains only preprocessor constants: `mm...` register names mapped to numeric offsets, plus matching `..._BASE_IDX` constants, almost all `0`. These definitions are used by AMDGPU driver code to address memory-mapped hardware registers symbolically instead of hard-coding offsets.

Important visible structure:

- Header guard: `_gc_10_1_0_OFFSET_HEADER`.
- License: MIT-style AMD copyright, 2019.
- Global SQ debug offsets appear before address blocks:
  - `mmSQ_DEBUG_STS_GLOBAL` at `0x10A9`
  - `mmSQ_DEBUG_STS_GLOBAL2` at `0x10B0`
- Address blocks are documented with comments giving hardware block names and base addresses:
  - `gc_sdma0_sdma0dec`, base `0x4980`
  - `gc_sdma1_sdma1dec`, base `0x6180`
  - `gc_grbmdec`, base `0x8000`
  - `gc_cpdec`, base `0x8200`
  - `gc_padec`, base `0x8800`
  - `gc_sqdec`, base `0x8c00`

The SDMA sections dominate this chunk. `mmSDMA0_*` offsets run from `0x0000` through the visible `0x0429` range, and `mmSDMA1_*` mirrors the same layout starting at `0x0600` through the visible `0x0a29` range. The repeated per-queue register families include `GFX`, `PAGE`, and `RLC0` through `RLC7`, each with ring buffer control/base/read/write pointer registers, indirect buffer registers, doorbell registers, context/status registers, preempt registers, CSA address registers, AQL control, minor pointer update, and mid-command data registers.

The GRBM block defines graphics register bus manager control/status/error/scratch registers such as `mmGRBM_CNTL`, `mmGRBM_STATUS`, `mmGRBM_SOFT_RESET`, `mmGRBM_GFX_CNTL`, `mmGRBM_READ_ERROR`, `mmGRBM_WRITE_ERROR`, `mmGRBM_IOV_ERROR`, and `mmGRBM_SCRATCH_REG0` through `mmGRBM_SCRATCH_REG7`.

The CP block defines command processor status, queue, threshold, pointer, and diagnostic registers, including `mmCP_CPC_STATUS`, `mmCP_CPF_STATUS`, `mmCP_MEC_CNTL`, `mmCP_BUSY_STAT`, `mmCP_STAT`, `mmCP_RB*_RPTR`, `mmCP_CMD_INDEX`, and `mmCP_CMD_DATA`. Notably, `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` are aliases with the same offset `0x0f60`.

The PA/VGT/SQ visible sections define graphics pipeline, primitive assembly, shader, and frontend control/status registers such as `mmVGT_*`, `mmPA_*`, `mmGE_*`, `mmWD_*`, `mmSQ_CONFIG`, `mmSQC_CONFIG`, `mmLDS_CONFIG`, `mmSH_MEM_*`, and shader-rate/interruption registers.

Dependencies and integration role:

- This file has no C functions, structs, includes, or runtime logic.
- It is intended to be included by AMDGPU driver implementation files and paired with corresponding mask/shift headers for bitfield manipulation.
- The constants are ABI/binary-tooling-relevant because incorrect offsets cause reads/writes to the wrong hardware registers.
- The `BASE_IDX` values likely feed existing AMDGPU register access macros that combine an IP block base index with the register offset.

Risks and study notes:

- Treat the values as hardware specification data, not normal maintainable logic. Manual edits are high risk.
- Repeated SDMA0/SDMA1 layouts make copy/paste or generation errors easy to miss; aliases and missing `_BASE_IDX` lines should be checked against generation source if modifying.
- Some definitions visible here lack a following `_BASE_IDX`, for example `mmSDMA0_GPU_IOV_VIOLATION_LOG`, `mmSDMA0_GFX_DOORBELL_LOG`, and corresponding SDMA1 log registers. That may be intentional, but consumers expecting paired constants could fail.
- The chunk ends mid-definition at `mmSQ_SHADER_TBA_LO_BASE_IDX`, so the SQ block and file footer are not visible. No conclusions should be drawn about the complete file beyond this partial view.

### Chunk 2: `chunk-7229f798e6ef-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

This chunk is a generated-style AMD GPU GC 10.1.0 register offset header. It contains only preprocessor constants mapping symbolic MMIO register names to hexadecimal register offsets, plus companion `*_BASE_IDX` constants, all visible here set to `0`. There are no functions, structs, includes, or executable logic in this chunk.

Purpose: provide symbolic offsets for graphics/compute hardware blocks so driver code can read/write registers without hard-coded numeric addresses. The comments group definitions by hardware `addressBlock` and document the block base address, e.g. `gc_shsdec`, `gc_tpdec`, `gc_rbdec`, `gc_gcvml2vcdec`, `gc_shdec`, and `gc_cppdec`.

Important symbols include shader/SQ tracing and watchpoint registers such as `mmSQ_WATCH*_ADDR_*`, `mmSQ_THREAD_TRACE_*`; SPI shader programming registers for PS/VS/GS/ES/HS/LS stages such as `mmSPI_SHADER_PGM_LO_PS`, `mmSPI_SHADER_USER_DATA_VS_0`, `mmSPI_SHADER_PGM_RSRC*_HS`; compute dispatch registers such as `mmCOMPUTE_DISPATCH_INITIATOR`, `mmCOMPUTE_DIM_*`, `mmCOMPUTE_PGM_*`, `mmCOMPUTE_USER_DATA_*`; VM/TLB registers such as `mmGCVM_CONTEXT*_CNTL`, `mmGCVM_INVALIDATE_ENG*_REQ/ACK/SEM`, page-table base/start/end address registers, and protection fault registers; render backend/tile registers such as `mmGB_TILE_MODE*`, `mmGB_MACROTILE_MODE*`, `mmGB_ADDR_CONFIG`; and command processor/ring registers such as `mmCP_RB*_BASE`, `mmCP_RB*_CNTL`, `mmCP_INT_*`, `mmCP_ME*_PIPE*_PRIORITY`.

Several symbols are intentional aliases sharing the same offset, which is important for compatibility with naming used by different driver paths or hardware documentation. Examples visible here include `mmSQ_WREXEC_EXEC_HI` and `mmSQ_WREXEC_EXEC_LO` both at `0x1151`; `mmSPI_SHADER_PREF_PRI_ACCUM_*` and `mmSPI_SHADER_USER_ACCUM_*` sharing offsets; `mmCOMPUTE_DESTINATION_EN_SE*` and `mmCOMPUTE_STATIC_THREAD_MGMT_SE*`; and multiple `mmCP_RB0_*` aliases for generic `mmCP_RB_*`.

Dependencies are implicit: users of this header likely combine these offsets with AMDGPU register access macros and separate bitfield/mask headers. This file by itself does not define register field layouts, access methods, locking, ordering, or hardware sequencing.

Integration role: this is ABI/binary-tooling-relevant driver source because these constants define the numeric contract between kernel driver code and GC 10.1.0 hardware MMIO/register programming. Incorrect offsets can cause writes to the wrong hardware block, especially in command processor, VM invalidation, shader program, and memory-address decoding paths.

Risks: the file is large, repetitive, and easy to misuse by selecting the wrong generation-specific header or wrong alias name. Duplicate offsets are not necessarily errors, but automated tools that assume one symbol per address may report false positives. The chunk begins and ends mid-file, with the final line truncated at `mmCPC_DDID_BASE_ADDR_LO`, so completeness cannot be assessed from this view. Address block base comments are descriptive; the actual constants are offset values, not full byte addresses, so consumers must use the repository’s expected register addressing convention.

Study notes: treat this as hardware register data, not hand-written logic. When tracing behavior, search for individual `mm...` symbols in driver code and pair them with field-definition headers. Pay special attention to grouped register families: shader stage blocks have repeated PS/VS/GS/ES/HS/LS layouts, GCVM context registers repeat across contexts `0..15`, and invalidation registers repeat across engines `0..17`.

### Chunk 3: `chunk-7229f798e6ef-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

Partial generated-style AMD GPU register offset header for GC 10.1.0. This chunk is almost entirely preprocessor constants mapping symbolic MMIO/register names to hex offsets, plus paired `*_BASE_IDX` selectors. No functions, structs, includes, or guards are visible in this chunk.

Important visible areas:

- CP/CPC/GFX queue control around `0x1e6b-0x1f5a`: DDID base/control, GFX HPD fence registers, MQD/HQD queue state, ring-buffer doorbell/pointer registers, CE queue registers, DMA watch registers, RCIU CAM access, UTCL1 status, and CP soft reset/control.
- `gc_spipdec` base `0xc700`: SPI arbitration, wave/debug trap controls, compute queue reset, CU reservation registers, and shader resource limit controls.
- `gc_cpphqddec` base `0xc800`: compute HQD/HPD queue descriptor registers including PQ/IB/EOP/context-save, dequeue, semaphore, DDID, AQL, and queue status/control.
- `gc_didtdec` and `gc_gccacdec`: DIDT indirect access plus GC CAC, EDC, throttle, power/perf, and CAC indirect registers.
- `gc_tcpdec`: TCP watchpoint and UTCL0/perf counter filter registers.
- `gc_gdspdec`: GDS VMID base/size tables for VMID0-15, GWS/OA per-VMID allocation, reset, context-switch counters, and status registers.
- `gc_gfxdec0` base `0x28000`: graphics context state registers with `BASE_IDX 1`, including DB depth/stencil state, PA scissor/viewport/clip state, CB blend/color target state, VGT draw/tessellation/streamout state, SPI pixel shader input state, and many repeated per-viewport/per-render-target definitions.
- `gc_gfxudec` base `0x30000`: CP user/data path registers for EOP fences, streamout/stat counters, scratch registers, append/atomic/semaphore/coherency/DMA/IB command buffer state, metadata bases, indirect draw/dispatch addresses, and GRBM/VGT user-mode registers. The chunk ends mid-symbol at `mmVGT_IND...`.

Several symbols are aliases for the same offset and base index, which matters for readers and tooling: examples include `mmCPC_DDID_*` and `mmCP_DDID_*`, `mmCPG_RCIU_CAM_DATA_PHASE*`, `mmCP_HPD_MES_ROQ_OFFSETS` and `mmCP_HPD_ROQ_OFFSETS`, `mmCP_HQD_DMA_OFFLOAD` and `mmCP_HQD_OFFLOAD`, `mmCP_PIPEID` and `mmCP_RINGID`, and ME/PFP/GDS atomic aliases.

Dependencies are purely textual from this visible chunk: consumers must include this header and use the `mm...` macros with whatever register access layer understands `*_BASE_IDX`. No bit masks or field shifts are present here, so correct programming requires companion register-field headers or hardware documentation not shown.

Integration role: this file is a hardware address map for AMD DRM GC 10.1.0 support. It lets driver code refer to stable symbolic names instead of raw offsets when programming queues, shader/graphics state, counters, GDS, TCP, SPI, and CP command processor registers.

Risks and study notes:

- Treat values as hardware ABI: changing constants or aliases can break MMIO programming.
- `BASE_IDX` changes from `0` to `1` at visible `gc_gfxdec0/gc_gfxudec` blocks; access helpers likely depend on that distinction.
- Many repeated register families are manually easy to mis-index: VMID0-15, viewport0-15, color target0-7, CU reservation0-15.
- This chunk is partial at both ends, so file guards, licensing, generation metadata, preceding address blocks, and trailing registers are not visible.

### Chunk 4: `chunk-7229f798e6ef-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

This chunk is a generated-style AMDGPU ASIC register offset header for the GC 10.1.0 graphics IP block. It contains only preprocessor constants mapping register symbolic names to MMIO/register offsets plus paired `_BASE_IDX` constants, almost all set to `1`.

Purpose: provide compile-time register identifiers used by AMDGPU driver code when programming or reading GC hardware registers. The visible range covers geometry/streamout, shader/thread-trace, GDS, MES, GUS/GL1/CH/GL2 cache fabric blocks, performance counter data/select registers, RLC control/status/debug/power-management registers, and the beginning of power/clock-gating register definitions.

Important visible symbols/configuration:
- Geometry and draw setup: `mmVGT_*`, `mmGE_*`, `mmWD_*`, `mmIA_MULTI_VGT_PARAM_PIPED`.
- Shader/thread trace/cache controls: `mmSQ_THREAD_TRACE_USERDATA_*`, `mmSQC_CACHES`, `mmSPI_CONFIG_CNTL*_REMAP`.
- GDS atomics and resource control: `mmGDS_*`.
- MES control/debug registers in `gc_cprs64dec`: `mmCP_MES_*`, including program counters, trap/debug CSR-like registers, doorbell controls, GP registers, and perf count control.
- Memory/cache/fabric blocks: `mmGUS_*`, `mmGL1*`, `mmCH*`, `mmGL2*`.
- Performance counter data block `gc_perfddec`: many `*_PERFCOUNTER*_LO/HI` registers for CP, GRBM, GE, PA, SPI, SQ, SX, GDS, TA/TD/TCP, GL1/GL2, CB/DB, RLC/RMI/GCR/UTCL1, etc.
- Performance counter select/control block `gc_perfsdec`: matching `*_PERFCOUNTER*_SELECT`, `*_SELECT1`, mode, filter, SPM, and perfmon control registers.
- RLC blocks: `mmRLC_*`, `mmRLC_RLCS_*`, `mmRLC_SPP_*`, `mmRLC_SPM_*`, `mmRLC_PACE_*`, `mmRLC_SRM_*`, covering microcode control, safe mode, SMU messaging, timers, clock counts, power gating, SPM/SQTT, shader profiling, and debug/status.
- Power block begins at `gc_pwrdec`: `mmCGTS_*`, `mmCGTT_*`, and per-SA/WGP/CU/SIMD clock/power controls.

Dependencies are implicit rather than included in this chunk: consumers must know how AMDGPU register access macros combine these offset constants with base-index/address-space tables. This file itself has no functions, types, includes, or executable logic in the visible region.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver code, debug tooling, perf tooling, and firmware-adjacent paths can use these stable symbolic names instead of hard-coded numeric offsets. The `// addressBlock` comments preserve hardware block grouping and base addresses, useful for tracing register ownership.

Risks:
- Wrong offsets would directly target the wrong hardware register; this can break GPU init, power management, perf collection, or debugging.
- Some aliases share offsets, e.g. `mmCP_MES_INTR_ROUTINE_START` and `mmCP_MES_MTVEC_LO` at `0x2801`, and `mmRLC_GPM_STAT` / `mmRLC_RLCS_GPM_STAT` at `0x4e6e`; consumers must treat these as intentional hardware aliases, not duplicate-definition mistakes.
- This chunk starts and ends mid-file, so header guards, includes, licensing, and later register definitions are not visible.
- The repeated `_BASE_IDX 1` values are part of register-address calculation; changing them mechanically would be unsafe.

Study notes: read this as a register map, not hand-written logic. The address-block comments are the main structure. Pair data registers such as `*_LO/HI` with their corresponding select/config registers in later/nearby perf blocks. For compiler or binary-tooling research, the key point is symbolic-to-numeric lowering: higher-level AMDGPU code likely expands these constants into MMIO packet/register accesses.

### Chunk 5: `chunk-7229f798e6ef-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

This chunk is the tail of an AMD GPU GC 10.1.0 register-offset header. It defines preprocessor constants mapping symbolic register names to MMIO or indirect-register offsets, plus matching `_BASE_IDX` constants for many `mm*` registers. It is data/configuration source rather than executable logic.

Important symbol groups visible here:

- `mmCGTS_*` and `mmCGTT_*`: clock-gating / clock-control registers for shader arrays, WGPs, CUs, SIMD blocks, SPI, SQ, SX, TD/TA/TCP, DB/CB, GL2, CP, RLC, and related GC blocks.
- `mmCP_*`: command processor microcode and instruction-cache base/control registers, including PFP, ME, CE, CPC, MEC, and MES aliases.
- `mmRLC_*`: RLC virtualization, timers, interrupt, checksum, microcode, scratch, IRAM, SRM, semaphore, and bootload register offsets.
- `mmSDMA0_*` / `mmSDMA1_*`: SDMA hypervisor-side microcode, VM context, VF enable, reset, context register type, and VM control offsets.
- `mmGCMC_*` / `mmGCVM_*`: graphics VM shared hypervisor registers, including VF framebuffer size/offset entries for VF0-VF31, MARC base/reloc/length registers, IOMMU controls, and per-VF PCIe ATS controls.
- `ixGC_CAC_*`, `ixSE_CAC_*`: indirect CAC/power accounting, stall-pattern, accumulator, override, LUT, and fixed-pattern counter registers.
- `ixGLB_*`, `ixSE_*`: SPM sample-delay indirect registers for global and shader-engine blocks.
- `ixSQ_*`: SQ wave debug/status register offsets, including wave mode/status, PC, instruction, TTMP registers, `EXEC`, scratch, XNACK mask, and interrupt-word aliases.
- `ixDIDT_*`: DIDT throttle/stall/power-control registers for SQ, DB, TD, and TCP, with repeated control, EDC, weight, pattern, and event-counter layouts.

Dependencies are implicit C preprocessor usage only: downstream AMDGPU source can include this header and use the constants with register access macros. The visible chunk itself has no includes, types, functions, or runtime dependencies.

Integration role: this file is part of the ASIC register ABI surface inside the AMD DRM driver. The numeric offsets must match hardware documentation/generated register databases. Many names are structured for generated access patterns: `mm*` MMIO-style symbols often have a corresponding `_BASE_IDX`, while `ix*` symbols represent indirect-indexed register spaces.

Risks and maintenance notes:

- Numeric accuracy is critical; a wrong offset can target the wrong hardware register.
- Several symbols intentionally alias the same offset, such as `mmCP_ME_RAM_RADDR` / `mmCP_ME_RAM_WADDR`, `mmCP_MES_IC_BASE_LO` / `mmCP_MES_MIBASE_LO`, and `ixSQ_INTERRUPT_WORD_*`. Consumers must understand whether aliases are semantic views of the same register.
- The file is likely generated or table-derived; manual edits are high risk unless synchronized with the source register specification.
- Repeated VF ranges, WGP/CU ranges, and per-block DIDT/CAC layouts are regular but not fully uniform, so automated assumptions should still validate actual defines.
- This chunk ends with `#endif`, but the opening guard and earlier register ranges are outside the provided view.
