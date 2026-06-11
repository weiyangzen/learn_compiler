# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h/chunk-314936ae7ad5-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h/chunk-314936ae7ad5-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h/chunk-314936ae7ad5-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h/chunk-314936ae7ad5-00004-of-00005_research.md` |
| 5 | 1048576-1051825 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h/chunk-314936ae7ad5-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-314936ae7ad5-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`

Partial C header defining AMD GC 11.5.0 register offsets for the DRM AMDGPU stack. The visible chunk is pure preprocessor data: a copyright/license block, header guard `_gc_11_5_0_OFFSET_HEADER`, and many `#define` constants mapping symbolic register names to numeric offsets plus paired `*_BASE_IDX` values.

Purpose: provide ABI/hardware-facing register address metadata for graphics/compute blocks. Consumers can refer to stable symbolic names such as `regSDMA0_CNTL`, `regGRBM_STATUS`, `regCP_STAT`, `regSQ_CONFIG`, `regGCVM_L2_CNTL`, etc., instead of hard-coded offsets.

Important visible organization:
- `addressBlock` comments group registers by hardware block and give a base address, but the base addresses are comments only in this chunk.
- `gc_sdma0_sdma0dec` is the largest visible block, covering SDMA0 control/status, microcode, queue ring buffers, doorbells, preemption, mid-command save data, and queues 0 through 7.
- SDMA hypervisor/perf/power blocks use `*_BASE_IDX 1`, e.g. `regSDMA0_UCODE_ADDR`, `regSDMA0_PERFCNT_*`, `regGFX_ICG_SDMA0_CTRL`.
- Core graphics blocks include GRBM (`regGRBM_*`), CP command processor (`regCP_*`), primitive/geometry frontend (`regVGT_*`, `regWD_*`, `regGE_*`, `regPA_*`), shader/SQ/SPI/SX blocks, texture blocks (`regTD_*`, `regTA_*`), GDS, render backend/color/depth (`regDB_*`, `regCB_*`, `regGB_*`), GCEA arbitration, RMI, UTCL1, GCMC/GCVM virtual memory, ATC L2, and L2 TLB registers.
- VM-related ranges are highly regular: contexts 0-15, invalidation engines 0-17, page table base/start/end address register pairs, and low/high 32-bit address pairs.

Dependencies are minimal in the visible text: no includes, typedefs, structs, or functions. The file depends only on C preprocessor inclusion and on downstream code knowing how to combine register offsets with `*_BASE_IDX` and the AMD register access helpers.

Integration role: this is a generated-style hardware map header. It is likely included by AMDGPU GC 11.5.0 implementation code and paired with separate mask/shift headers for bit fields. The symbols are compile-time constants used in MMIO/register programming, diagnostics, reset paths, queue setup, VM invalidation, perf counters, and clock/power controls.

Risks and gotchas:
- Numeric offset collisions are visible across blocks, especially when `BASE_IDX` differs; consumers must preserve the paired base index.
- `regCP_RB0_RPTR` and `regCP_RB_RPTR` intentionally share offset `0x0f60`, so name aliases may exist.
- `regSDMA0_GPU_IOV_VIOLATION_LOG_BASE_IDX` appears without a visible matching offset macro in this chunk.
- The chunk ends mid-definition at `regGCUTCL2_PERFCOUNTER3_CFG_BASE_IDX`, so do not treat the visible text as a complete compilable header.
- Because these are hardware register constants, small value/name edits can cause severe device bring-up, reset, VM, or queue-management failures.

Study notes: read this as a register dictionary, not executable logic. Track patterns by block prefix first, then by repeated low/high, context-indexed, queue-indexed, and perf-counter-indexed families. For compiler or binary-tooling study, this file is useful as an example of large generated C header data that expands the preprocessor symbol space but contributes no runtime control flow by itself.

### Chunk 2: `chunk-314936ae7ad5-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h` (partial chunk)

Purpose: this header is a register-offset map for AMD GC 11.5.0 hardware. The visible chunk is entirely `#define` data: symbolic register names mapped to numeric MMIO offsets, plus companion `*_BASE_IDX` constants and `// addressBlock` / `// base address` comments that partition the register space by hardware block.

Important symbols/configuration:
- VM/L2/TLB/perf blocks: `regGCUTCL2_*`, `regGC_ATC_L2_*`, `regGCL2TLB_*`, `regGCVM_*`, `regGCUTC_*` cover translation controls, IOMMU/ATS, and perf-counter select/config/result registers.
- Shader programming state in `gc_shdec`: large families such as `regSPI_SHADER_PGM_*_{PS,GS,HS}`, `regSPI_SHADER_USER_DATA_*`, `regSPI_SHADER_REQ_CTRL_*`, `regSPI_SHADER_USER_ACCUM_*`, plus compute-stage state like `regCOMPUTE_PGM_*`, `regCOMPUTE_DIM_*`, `regCOMPUTE_RESOURCE_LIMITS`, `regCOMPUTE_USER_DATA_*`.
- Command processor blocks in `gc_cppdec` / `gc_cpphqddec`: `regCP_RB*`, `regCP_INT_*`, `regCP_ME*`, `regCP_MEC*`, `regCP_GFX_HQD_*`, `regCP_HQD_*`, `regCPC_*`, `regCPF_*`, `regCPG_*` define ring-buffer, interrupt, queue descriptor, preemption, doorbell, and microengine control registers.
- Frontend/raster/depth/color state in `gc_gfxdec0`: `regDB_*`, `regPA_SC_*`, `regPA_CL_*`, `regPA_SU_*`, `regCB_*`, `regSPI_PS_INPUT_*`, `regVGT_*`, `regGE_*`, `regSX_*` cover draw-context programming for depth/stencil, scissors/viewports, clipper, shading inputs, blend/color targets, tessellation, and NGG/raster behavior.
- Other subsystem slices: `regSPI_ARB_*` and `regSPI_WCL_*` (`gc_spipdec`), `regTCP_WATCH*` (`gc_tcpdec`), `regGDS_*` (`gc_gdspdec`), `regRAS_*` (`gc_rasdec`), and the start of PF/VF GRBM/CP virtualization-related registers.

Dependencies: this file has no executable logic and depends only on the C preprocessor. Its practical consumers are driver code that performs MMIO register reads/writes, typically alongside related shift/mask headers for field packing; those helpers are not visible here.

Integration role: this is ABI-like hardware description data. Driver code uses these constants to program graphics, compute, queueing, VM, and debug/perf blocks with ASIC-specific addresses. The `addressBlock` comments are important for mentally mapping which subsystem a register belongs to, and the `*_BASE_IDX` values likely feed higher-level register-indexing macros in surrounding AMDGPU code.

Risks:
- Alias-heavy definitions can be easy to misuse: several names share the same offset (`regCP_RB0_BASE`/`regCP_RB_BASE`, `regCP_ME0_PIPE0_PRIORITY`/`regCP_RING0_PRIORITY`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`), so callers must pick the name matching the active context.
- No type safety or field semantics exist here; correctness depends on matching the right companion bitfield definitions elsewhere.
- Manual edits would be high risk. The repetitive structure strongly suggests generated source, so hand changes could desynchronize from the underlying hardware database.
- This chunk is partial: it starts mid-file and ends mid-definition (`regGRBM_GFX_CNTL_`), so conclusions should stay limited to visible register families.

Study notes:
- Read by address block, not linearly. The comments give the best subsystem boundaries.
- `*_BASE_IDX` alternates mostly between `0` and `1`; treat it as indexing metadata rather than a register value.
- The `gc_shdec` and `gc_gfxdec0` portions are the densest areas for compiler/driver interaction: shader program base/resource registers, user SGPR data windows, PS input routing, viewport/scissor state, and color/depth target programming.
- For queueing/compute research, the `CP_*`, `CP_HQD_*`, and `COMPUTE_*` families are the key visible interfaces.

### Chunk 3: `chunk-314936ae7ad5-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`

This chunk is a hardware register offset header for AMD GPU Graphics Core `gc_11_5_0`. It consists entirely of C preprocessor `#define` constants mapping symbolic register names to numeric MMIO/register offsets, plus paired `*_BASE_IDX` constants. The visible portion is a partial slice of a much larger generated-style register map.

Purpose:
- Provides compile-time symbolic names for GC 11.5.0 register offsets used by AMD DRM driver code.
- Organizes registers by commented `addressBlock` regions and hardware base addresses, for example `gc_pfvf_padec`, `gc_pfonly_didtdec`, `gc_gfxudec`, `gc_cprs64dec`, `gc_gl2dec`, and `gc_perfddec`.
- Enables driver code to refer to registers such as `regCP_EOP_DONE_ADDR_LO`, `regGRBM_GFX_INDEX`, or `regGL2C_CTRL` without hardcoding raw offsets at call sites.

Important symbols and configuration:
- Every visible register has a `reg...` macro with a hexadecimal offset and a matching `reg..._BASE_IDX` macro, almost always set to `1`.
- Visible register families include:
  - PA/SC rasterization and variable-rate shading controls: `regPA_SC_VRS_SURFACE_CNTL`, `regPA_SC_BINNER_*`, `regPA_SC_TRAP_SCREEN_*`.
  - SQ shader/debug memory state: `regSQ_RUNTIME_CONFIG`, `regSH_MEM_BASES`, `regSQ_SHADER_TBA_LO/HI`.
  - CP command processor and graphics user config registers: `regCP_EOP_DONE_*`, `regCP_PIPE_STATS_*`, `regCP_DMA_*`, `regCP_IB*`, `regCP_ME_COHER_*`.
  - GDS registers and atomics: `regGDS_RD_*`, `regGDS_WR_*`, `regGDS_ATOM_*`, `regGDS_STRMOUT_*`.
  - MES/MEC/RS64 control and state: `regCP_MES_*`, `regCP_MEC_*`, `regCP_GFX_RS64_*`.
  - Cache/interconnect blocks: `regGL1*`, `regCH*`, `regGL2*`, `regGL1H*`.
  - Performance counters: `regCPG_PERFCOUNTER*`, `regGRBM_PERFCOUNTER*`, `regPA_SC_PERFCOUNTER*`, `regSQG_PERFCOUNTER*`, `regTCP_PERFCOUNTER*`.
- Some aliases intentionally share the same offset, e.g. `regCP_HPD_MES_ROQ_OFFSETS` and `regCP_HPD_ROQ_OFFSETS`, `regSCRATCH_REG_ATOMIC` and `regSCRATCH_REG_CMPSWAP_ATOMIC`, and several `CP_*` / `CP_ME_*` aliases. This matters for users searching by hardware manual name.

Dependencies:
- The chunk has no includes, types, functions, structs, or executable code.
- It depends on consumers knowing how to combine register offsets and `BASE_IDX` values with AMDGPU register access helpers elsewhere.
- The comments expose hardware address block boundaries but do not define the address arithmetic in this chunk.

Integration role:
- This file is ABI/binary-tooling-relevant because the numeric register offsets are the contract between driver code and GPU hardware.
- It is likely included by AMDGPU GC 11.5.0 implementation files, diagnostics, power management, reset, command processor setup, performance monitoring, and debug paths.
- The register namespace supports multiple hardware domains: PF/VF-visible registers, PF-only registers, user-config registers, RS64 firmware-facing registers, cache controls, and performance counters.

Risks:
- Any incorrect offset or `BASE_IDX` value can cause reads/writes to the wrong hardware register, with effects ranging from broken initialization to GPU hangs.
- Alias macros sharing offsets are intentional-looking but risky for automated deduplication or refactoring; removing “duplicate” symbols could break consumers using alternate hardware names.
- This generated-style header is fragile under manual edits. Formatting consistency helps downstream scripts and reviewers spot changed offsets.
- The chunk starts mid-file, so header guards, includes, generator metadata, and surrounding address blocks are not visible.

Study notes:
- Treat this as data, not logic: the main task is mapping symbolic names to register addresses.
- Learn the block comments first; they explain register clustering better than individual macro names.
- For code navigation, search by prefix: `regCP_`, `regSQ_`, `regGL2C_`, `regPA_SC_`, `regCP_MES_`, etc.
- When comparing hardware generations, focus on offset changes, removed aliases, and new block ranges rather than formatting noise.

### Chunk 4: `chunk-314936ae7ad5-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 11.5.0. It contains only preprocessor constants mapping symbolic register names to numeric MMIO or indirect-register offsets, plus paired `*_BASE_IDX` macros, consistently `1` in this visible range.

Important symbol groups visible here:

- Performance counter result registers: `regTCP_PERFCOUNTER*_LO/HI`, `regGL2C_*`, `regGL2A_*`, `regGL1C_*`, `regCHC_*`, `regCB_*`, `regDB_*`, `regRLC_*`, `regRMI_*`, `regGCR_*`, `regPA_PH_*`, `regUTCL1_*`, `regGL1A_*`, `regGL1H_*`, `regCHA_*`.
- `gc_perfsdec` block at base `0x36000`: performance counter selector/control registers for CP, GRBM, GE, PA, SPI, PC, SQ/SQG, SX, GDS, TA/TD/TCP, GL cache blocks, CB/DB, RLC SPM, RMI, GCR, PA_PH, UTCL1, CHA.
- Thread trace registers: `regSQ_THREAD_TRACE_*`, including buffer base/size, masks, write pointer, status, draw/marker counters, dropped counter.
- RLC streaming/perf monitor controls: `regRLC_SPM_*`, ring base/size/pointers, mux select address/data, accumulator RAM/control/status, pause/status, RSPM request/return registers.
- GRTAVFS/RTAVFS blocks: direct registers such as `regGRTAVFS_RTAVFS_REG_ADDR`, target frequency/voltage, reset, clock/PSM control, plus indirect `ixRTAVFS_REG0` through visible `ixRTAVFS_REG194`.
- Command processor microcode/register memory access aliases: `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` share `0x5814`; similar aliases exist for PFP/ME/MEC/MES base/bound registers.
- RLC control/status block: `regRLC_CNTL`, `regRLC_STAT`, clock counters, power-gating controls, GPM general registers, interrupts, semaphores, SPP profiling registers, residency counters, IH client status, LX6/XT core, IMU bootload controls.
- Power/clock-gating block: `regCGTT_*`, `regGFX_ICG_*`, `regICG_*`, `regSQ_*_CLK_CTRL`, covering SPI, VGT, IA, PA, SQ, SX, TA/TD, GDS, CB, GL1/GL2, TCP, UTCL1, CHC.
- Hypervisor/PSP-facing blocks: GRBM remap/security/CAM registers, SDMA status, RLC hypervisor semaphores, RLC firmware RAM/IRAM access registers, PSP debug and DM index registers.
- GFX IMU block: `regGFX_IMU_C2PMSG_0` through `_47`, access controls, IRQ/message/status registers, scratch registers, GTS offsets, PIC interrupt controls, clock/reset/DPM/RAM/core controls.
- Indirect register namespaces: `ixGC_CAC_*`, `ixSE_CAC_*`, `ixRTAVFS_*`, and start of `ixSQ_*`.

Dependencies are purely preprocessor-level: consumers include this header and use the symbolic offsets with AMDGPU register access helpers elsewhere. This chunk itself has no functions, types, includes, guards, or bitfield definitions visible.

Integration role: this file is ABI/hardware-interface critical. Driver code can refer to stable symbolic names while register access macros convert offsets and base indices into actual reads/writes. The duplicated aliases show that different driver subsystems may use different historical names for the same hardware address.

Risks:

- Offsets are hardware-contract values; a wrong hex value can cause reads/writes to unrelated GPU registers.
- Aliased definitions must remain intentionally identical; changing only one synonym would create subtle subsystem divergence.
- Some visible sequences are sparse, not continuous, so table-generation or validation code must not assume dense ranges.
- This chunk starts and ends mid-file; header guards, includes, and later `ixSQ_*` definitions are not visible.
- Formatting is mostly aligned, but `regGFX_IMU_STATUS` uses tabs; harmless for preprocessing but notable for generated-file consistency checks.

Study notes: treat `reg*` macros as MMIO register offsets grouped by address block comments, and `ix*` macros as indirect-index register IDs. The `_BASE_IDX` companion indicates which register aperture/base table entry consumers should use. For reverse engineering or driver tracing, the block comments are the best landmarks: `gc_perfsdec` for perf monitoring, `gc_rlcdec` for RLC/power management, `gc_pwrdec` for clock gating, and `gc_gfx_imu_*` for IMU firmware messaging.

### Chunk 5: `chunk-314936ae7ad5-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`

This chunk is the tail of a generated-style AMD GPU register offset header for the GC 11.5.0 block. It defines numeric offsets for SQ wave debug/state registers, then closes the header guard with `#endif`.

Important visible symbols:

- `ixSQ_WAVE_IB_DBG1`
- `ixSQ_WAVE_FLUSH_IB`
- `ixSQ_WAVE_FLAT_SCRATCH_LO`
- `ixSQ_WAVE_FLAT_SCRATCH_HI`
- `ixSQ_WAVE_HW_ID1`
- `ixSQ_WAVE_HW_ID2`
- `ixSQ_WAVE_POPS_PACKER`
- `ixSQ_WAVE_SCHED_MODE`
- `ixSQ_WAVE_IB_STS2`
- `ixSQ_WAVE_SHADER_CYCLES`
- `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP15`
- `ixSQ_WAVE_M0`
- `ixSQ_WAVE_EXEC_LO`
- `ixSQ_WAVE_EXEC_HI`

The offsets are simple preprocessor constants, mostly in the `0x010d`-`0x011d` range for wave instruction/debug/status registers and `0x026c`-`0x027f` for temporary/vector execution state registers. There are no functions, types, includes, or runtime logic in this visible section.

Dependencies are implicit: consumers must include this header and use these `ix*` register index constants with AMDGPU register access helpers elsewhere. This file itself has no visible dependency except the surrounding header guard, whose opening is outside this chunk.

Integration role: these constants provide ABI/hardware-facing register identifiers for AMD GPU driver code, likely used by debug, trap, shader, or wavefront inspection paths that need stable symbolic names instead of raw offsets.

Risks and study notes:

- The first visible line is truncated and only shows `0x0109`; its macro name is unavailable in this chunk and should not be assumed.
- These values are hardware-contract constants. Any incorrect edit can break low-level GPU register access.
- The `TTMP`, `EXEC`, `M0`, scratch, and wave status names indicate this area is relevant when studying shader wavefront state capture/debugging.
- Because this appears generated or vendor-supplied, changes should usually come from the upstream register definition source rather than hand edits.
