# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h/chunk-62834d869dfb-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h/chunk-62834d869dfb-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h/chunk-62834d869dfb-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h/chunk-62834d869dfb-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h/chunk-62834d869dfb-00005-of-00006_research.md` |
| 6 | 1310720-1436771 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h/chunk-62834d869dfb-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-62834d869dfb-00001-of-00006`

## Partial File: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

**Purpose**  
Register-offset definition header for AMD GPU GC 10.3.0 hardware blocks. It exposes `#define` macros mapping symbolic register names to MMIO offsets plus companion `*_BASE_IDX` values, so low-level DRM/AMDGPU code can address hardware registers without hardcoding literals.

**Important symbols / configuration**  
Visible content is entirely macro data, organized by hardware address block comments:
- Global SQ debug registers: `mmSQ_DEBUG_STS_GLOBAL`, `mmSQ_DEBUG_STS_GLOBAL2`, `mmSQ_DEBUG`.
- `gc_sdma0_sdma0dec` and `gc_sdma1_sdma1dec`: very large register maps for SDMA engines 0 and 1.
  - Common control/status: `*_CNTL`, `*_STATUS_REG`, `*_POWER_CNTL`, `*_CLK_CTRL`, `*_CHICKEN_BITS`, `*_VERSION`, `*_ID`.
  - Queue/ring management families:
    - `GFX_*` ring/IB/doorbell registers.
    - `PAGE_*` ring/IB/doorbell registers.
    - `RLC0_*` through `RLC7_*` ring/IB/doorbell registers.
  - VM/TLB/cache-related knobs: `*_UTCL1_*`, `*_TLBI_GCR_CNTL`, `*_TILING_CONFIG`, `*_GB_ADDR_CONFIG`.
  - Debug/error/maintenance: `*_ERROR_LOG`, `*_EDC_*`, `*_QUEUE_RESET_REQ`, `*_SCRATCH_RAM_*`, `*_MIDCMD_*`.
- `gc_grbmdec`: GRBM/global graphics control and status, including `mmGRBM_STATUS*`, `mmGRBM_SOFT_RESET`, `mmGRBM_PWR_CNTL*`, scratch regs, read/write error regs.
- `gc_cpdec`: command processor status/debug space, including `mmCP_*` busy/stalled status, instruction pointers, scratch/index/data regs, queue thresholds, ROQ/STQ/MEQ counters.
- `gc_padec`: primitive assembly / geometry front-end related offsets such as `mmVGT_*`, `mmPA_*`, `mmWD_*`, `mmGE_*`, shader-array config, DMA primitive control.

The naming pattern is consistent:
- `mm<REGNAME>`: offset constant.
- `mm<REGNAME>_BASE_IDX`: index selector, `0` in all visible entries here.
- Address block comments provide grouping and nominal base address metadata, but the actual macros hold per-block offsets.

**Dependencies**  
- This header depends on consumers that know how to combine these offsets with the proper MMIO base/window for GC 10.3.0 hardware.
- It pairs naturally with companion headers defining bitfields/masks for the same registers; this file alone provides offsets only.
- Kernel driver code likely includes this file in ASIC-version-specific register access paths, but no direct include/use sites are visible in the chunk.

**Integration role**  
This is ABI-adjacent hardware-description data for the driver. It forms part of the contract between AMDGPU code and the underlying GPU IP blocks:
- SDMA programming and queue management.
- GRBM status/reset/power management.
- CP scheduling/debug/status access.
- Front-end geometry/primitive assembly configuration.

Because these are symbolic offsets, any runtime code that writes or reads registers for GC 10.3.0 likely routes through this header, either directly or via generated access tables/macros.

**Risks**  
- High blast radius from wrong constants: a single bad offset can make register accesses hit unrelated hardware state.
- Duplication-heavy structure: `SDMA0`/`SDMA1` and `RLC0..7` families are mechanically repetitive, so copy/paste or generation errors are hard to spot by eye.
- The `*_BASE_IDX` values are uniformly `0` in the visible chunk; if other ASIC generations vary, portability bugs can arise when code assumes that invariant globally.
- This chunk ends mid-block (`mmPA_SC_BINNER_EVENT_CNTL_3`), so any study or verification based only on this excerpt is incomplete.

**Study notes**  
- Read this as a hardware map, not logic. The meaningful structure is in naming and block layout.
- For understanding SDMA, track the repeated ring pattern: `RB_CNTL`, `RB_BASE`, `RPTR/WPTR`, `IB_*`, `DOORBELL`, `CSA_ADDR`, `PREEMPT`, `MIDCMD_*`.
- GRBM and CP sections are useful anchor points for debugging hangs and busy/stall conditions because they expose status/error/instruction-pointer registers.
- To reason about actual register programming semantics, this file must be paired with field-definition headers and call sites that perform the reads/writes.

### Chunk 2: `chunk-62834d869dfb-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for the GC 10.3.0 register map. It consists entirely of C preprocessor `#define` constants mapping symbolic MMIO register names to register offsets, plus paired `_BASE_IDX` constants, all visible `_BASE_IDX` values being `0`.

The file is organized by commented hardware address blocks with base addresses, including `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, GCVM blocks, shader/compute blocks, command processor blocks, SPI blocks, and HQD blocks. These comments are important navigation metadata: they group offsets by GPU subunit rather than by software subsystem.

Important symbol families visible here include:

- `mmSQ_*`, `mmSQC_*`, `mmLDS_*`: shader queue/configuration, LDS, thread trace, watchpoints, and UTCL0 controls.
- `mmSPI_*`: shader processor interpolation/config, wave lifetime/status, trap/debug, shader resource controls, arbitration, and per-stage shader program/user-data registers.
- `mmGCVM_*`, `mmGCMC_VM_*`: GPU virtual memory L2 control, protection faults, invalidate engines, context page-table base/start/end registers, aperture and framebuffer range registers.
- `mmDB_*`, `mmCB_*`, `mmCC_RB_*`, `mmGB_*`: depth/color backend, render backend redundancy/disable, address config, backend mapping.
- `mmCOMPUTE_*`: compute dispatch dimensions, program addresses, resources, VMID, user data, relaunch/wave restore, and dispatch control.
- `mmCP_*`, `mmCPC_*`, `mmCPG_*`, `mmCPF_*`: command processor ring buffers, interrupts, VMID/preemption, MQD/HQD queue state, doorbells, watchdog/watch registers, and firmware program counters.
- `mmCP_HQD_*`: hardware queue descriptor offsets for packet queue, indirect buffer, doorbell, VMID, priority, and queue control.

Several names are intentional aliases to the same offset, which consumers must treat as hardware naming compatibility rather than duplicate-definition mistakes. Examples visible in this chunk include `mmSQ_WREXEC_EXEC_HI` and `mmSQ_WREXEC_EXEC_LO` both at `0x1151`, `mmCOMPUTE_DESTINATION_EN_SE*` sharing offsets with `mmCOMPUTE_STATIC_THREAD_MGMT_SE*`, and many command processor aliases such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`, `mmCP_RING_PRIORITY_CNTS`/`mmCP_ME0_PIPE_PRIORITY_CNTS`, and `mmCP_HPD_MES_ROQ_OFFSETS`/`mmCP_HPD_ROQ_OFFSETS`.

Dependencies are implicit: this header is meant to be included by AMD DRM driver code that performs register reads/writes through ASIC register accessor macros. The chunk itself has no functions, types, includes, guards, or bitfield definitions visible. It provides offsets only; field masks/shifts, access policies, sequencing, and reset values must come from other headers or driver logic not shown.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. These constants bind driver code to exact register addresses for GC 10.3.0 ASICs. Incorrect values can cause writes to the wrong hardware register, faulty GPU initialization, broken scheduling/VM invalidation, or debug/performance counter corruption.

Risks and study notes:

- The chunk begins mid-definition and ends mid-symbol, so file guards and adjacent register definitions are not visible.
- Do not renumber or deduplicate aliases mechanically; shared offsets may preserve different hardware/manual names used by different driver paths.
- Repeated register ranges, especially `GCVM_CONTEXT0..15` and invalidate engine `0..17`, should be studied as structured register banks even though they are emitted as flat macros.
- `_BASE_IDX` is consistently `0` here, but callers may still depend on the paired macro naming convention.
- This header contains offsets, not byte addresses necessarily; driver access macros may apply scaling or base selection outside this file.

### Chunk 3: `chunk-62834d869dfb-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

Partial header chunk defining AMD GC 10.3.0 GPU register offset macros. The visible content is entirely preprocessor constants mapping register names to numeric offsets plus paired `_BASE_IDX` constants. It is data/configuration for low-level AMDGPU register access, not executable logic.

Purpose: provides symbolic MMIO/register offsets for multiple GC address blocks, including compute queue/HQD registers, DIDT/CAC power-management registers, TCP watch/perf registers, GDS registers, graphics context registers, uconfig registers, and MES control/status registers.

Important symbols/configuration:
- HQD/CP queue registers around `0x1fc1`-`0x1fe8`, e.g. `mmCP_HQD_DEQUEUE_REQUEST`, `mmCP_HQD_EOP_*`, `mmCP_HQD_PQ_WPTR_*`, `mmCP_HQD_DEQUEUE_STATUS`.
- Address-block comments document hardware regions and base addresses, e.g. `gc_didtdec` base `0xca00`, `gc_gfxdec0` base `0x28000`, `gc_gfxudec` base `0x30000`, `gc_cprs64dec` base `0x32000`.
- GDS VMID/resource definitions cover VMID 0-15 base/size, GWS, OA, context-switch counters, reset, and memory clean registers.
- `gc_gfxdec0` defines many graphics pipeline context registers with `_BASE_IDX 1`: DB depth/stencil, PA scissor/viewport/clip, SPI shader inputs, SX blend, CB color targets 0-7, VGT/GE draw and tessellation state.
- `gc_gfxudec` defines CP event, counter, DMA, coherency, scratch, indirect-buffer, GDS, streamout, trap screen, thread trace, and remap registers.
- Aliased registers share offsets, such as `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD`, `mmCP_HQD_HQ_SCHEDULER0`/`mmCP_HQD_HQ_STATUS0`, `mmCP_RINGID`/`mmCP_PIPEID`, and several CP atomic/preop aliases.
- Chunk ends mid-definition at `#define`, so this is not a complete file view.

Dependencies/integration role: consumers likely include AMDGPU driver source that uses these macros with register read/write helpers and related mask/shift headers. The `_BASE_IDX` value is part of AMD’s generated register addressing scheme; visible blocks use base index `0` for earlier GC blocks and `1` for graphics/uconfig/MES regions.

Risks:
- These constants are hardware ABI-like definitions; wrong offsets or base indices can cause invalid MMIO access, GPU hangs, corruption, or silent misprogramming.
- Duplicate aliases are intentional-looking and should not be deduplicated mechanically.
- Because this chunk starts and ends inside the file, include guards, includes, generation metadata, and later definitions are unavailable.
- The visible numeric offsets are relative symbolic offsets; address-block base comments should not be confused with the macro values themselves without checking the register access layer.

Study notes: read this as generated hardware register metadata. Group related register families by prefix (`CP_`, `GDS_`, `PA_`, `DB_`, `CB_`, `VGT_`, `SPI_`, `MES_`) and by address-block comment. For compiler or binary-tooling study, the main relevance is how kernel code names hardware state and exposes stable constants for command processor, graphics pipeline, synchronization, counters, and queue management.

### Chunk 4: `chunk-62834d869dfb-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 10.3.0 ASIC blocks. It contains only C preprocessor constants mapping symbolic MMIO register names to numeric offsets, plus paired `_BASE_IDX` constants. The visible range starts mid-file around `CP_MES` general-purpose registers and ends mid-token in the `gc_hypdec` block, so this is a partial view rather than a complete header.

Important symbols are grouped by address block comments and base addresses. Visible blocks include `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, `gc_perfddec`, `gc_perfsdec`, several VM L2 and SDMA perf blocks, `gc_grtavfsdec`, `gc_rlcdec`, `gc_rlcrdec`, `gc_rlcsdec`, `gc_pwrdec`, and `gc_hypdec`. The naming convention is consistent: `mm<REGISTER>` gives an offset such as `0x4c00`, and `mm<REGISTER>_BASE_IDX` is usually `1`. Some hardware aliases intentionally share offsets, for example `mmGRTAVFS_RTAVFS_REG_ADDR` and `mmRTAVFS_RTAVFS_REG_ADDR`, `mmRLC_GPM_STAT` and `mmRLC_RLCS_GPM_STAT`, and several `CP_HYP_*` names paired with legacy `CP_*` names.

The file has no functions, types, control flow, or runtime dependencies. Its integration role is as low-level ABI-like source for AMDGPU register programming: driver code can include it to read/write specific GC registers through register-access macros elsewhere. The visible register families cover cache/interconnect controls, performance counter data/select registers, RLC power/clock/doorbell/firmware-control state, SDMA performance monitoring, shader/performance profiling, and CGTT clock-gating controls.

Risks are mostly correctness and compatibility risks. Any wrong numeric offset, missing alias, or incorrect `_BASE_IDX` can cause driver code to touch the wrong hardware register. Because this header encodes hardware contract data, edits should normally come from the same register-generation source as the rest of AMD ASIC headers, not manual renaming. The chunk boundaries are also risky for standalone analysis: the first visible line lacks its leading `#define`, and the last line is truncated at `#defi`, so this excerpt is not independently parseable.

Study notes: read this as a register map, not logic. Track blocks by the `// addressBlock` comments, then compare each register’s suffix: `_LO/_HI` are paired 64-bit counter halves, `_SELECT/_SELECT1/_MODE/_CFG` configure performance counters, `_CNTL/_CTRL/_STATUS/_STAT` indicate control/status surfaces, and doorbell registers use repeated `*_DATA_LO/HI` patterns. For compiler or binary-tooling study, the key lesson is how hardware-facing C headers expose fixed numeric interfaces through macros that downstream code treats as stable constants.

### Chunk 5: `chunk-62834d869dfb-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

This chunk is a partial view of an AMD GC 10.3.0 register-offset header. It defines preprocessor constants mapping symbolic register names to MMIO offsets plus matching `_BASE_IDX` selectors. The visible region covers command processor microcode/data registers, GRBM/RLC virtualization and status registers, SDMA hypervisor decode blocks, GCVM/IOMMU/PSP-related registers, and large SDMA2/SDMA3 decode register maps.

Important symbols are all `#define` constants, not functions or types. Registers use prefixes such as `mmCP_*`, `mmGRBM_*`, `mmRLC_*`, `mmSDMA{0..3}_*`, `mmGCMC_VM_*`, `mmGCVM_*`, and `mmGCUTC_*`. The `_BASE_IDX` values visibly distinguish address spaces: many CP/RLC/GCVM/SDMA hypervisor decode registers use base index `1`, while SDMA2/SDMA3 engine decode registers use base index `2`. Address-block comments document hardware regions and base addresses, including `gc_sdma0_sdma0hypdec` at `0x3e200`, `gc_sdma1_sdma1hypdec` at `0x3e280`, `gc_sdma2_sdma2hypdec` at `0x3e300`, `gc_sdma3_sdma3hypdec` at `0x3e380`, `gc_gcvmsharedhvdec` at `0x3ea00`, `gc_pspdec` at `0x3f000`, `gc_gcvml2pspdec` at `0x3f700`, `gc_sdma2_sdma2dec` at `0x70000`, and `gc_sdma3_sdma3dec` at `0x71000`.

Dependencies are implicit: this header is meant to be consumed by AMDGPU driver code or generated register accessor macros that combine symbolic offsets with the base-index table. The file itself has no includes, control flow, or validation in this chunk. Integration depends on exact spelling and numeric values matching the hardware register database; downstream C code likely references these names directly for register reads/writes.

The SDMA portions are highly regular. `SDMA2` begins at decode offset `0x0000` with global control/status registers, then repeated queue blocks for `GFX`, `PAGE`, and `RLC0` through `RLC7`. `SDMA3` mirrors the same layout starting at `0x0400`, visible through `SDMA3_RLC5_IB_CNTL` at the chunk end. Each queue block includes ring-buffer base/read/write pointer registers, IB base/size/registers, doorbell controls, context/status, preemption, CSA address, polling address, AQL control, minor pointer update, and mid-command data slots.

Risks are mostly ABI/hardware-contract risks. A wrong offset, base index, or alias can cause register access to hit the wrong MMIO location. Several aliases share identical offsets, such as `mmCP_CE_UCODE_DATA` and `mmCP_HYP_CE_UCODE_DATA`, `mmGRBM_CAM_*` and `mmGRBM_HYP_CAM_*`, and `mmCP_MES_IC_BASE_*` with `mmCP_MES_MIBASE_*`; consumers must understand whether aliases are semantic names for the same register or context-specific access paths. The chunk starts mid-line (`ne mmCP_CE_UCODE_DATA`) and ends mid-definition, so this view is incomplete and should not be used to judge file syntax by itself.

Study notes: treat this as generated hardware-description source rather than hand-written logic. Useful review targets are continuity of offset ranges, base-index consistency, repeated SDMA block stride patterns, and alias pairs with shared numeric values. For driver work, look up the paired mask/shift header or register accessor sites before changing any define, because this file only names addresses and does not describe bit fields or access ordering.

### Chunk 6: `chunk-62834d869dfb-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`

This chunk is the tail of an AMDGPU ASIC register offset header for GC 10.3.0 hardware. It contains only preprocessor constants: symbolic register names mapped to numeric offsets, plus `_BASE_IDX` constants for the visible MMIO-style `mmSDMA3_RLC*` registers. There is no executable logic here.

Purpose: provide compile-time register address definitions used by AMD GPU driver code to read/write hardware registers without hard-coded numeric literals.

Important symbols/configuration:
- `mmSDMA3_RLC5_*`, `mmSDMA3_RLC6_*`, `mmSDMA3_RLC7_*`: SDMA3 RLC queue/register sets for ring-buffer control, base pointers, read/write pointers, indirect buffer state, doorbells, context status, preemption, CSA addresses, AQL control, watermarking, and mid-command data/control.
- Every visible `mmSDMA3_RLC[5-7]_*_BASE_IDX` is `2`, indicating these offsets belong to base index group 2 in the register access scheme used elsewhere by AMDGPU macros.
- `ix*` constants define indexed-register offsets grouped by comments:
  - `gccacind`: graphics core CAC/power/stall-pattern controls, counters, weights, accumulators, override registers, and LUT update/status registers.
  - `secacind`: shader engine CAC control/override registers.
  - `spmglbind`: global SPM sample-delay registers for CPG/CPC/CPF/GDS/GCR/PH/GE/GUS/CHA/ATCL2/VML2/SDMA/GL2/EA/CHC paths.
  - `spmind`: shader-engine SPM sample-delay registers, especially per-SA and per-WGP TA/TD/TCP sample-delay offsets.
  - `grtavfsind`: sequential `ixRTAVFS_REG0` through `ixRTAVFS_REG165`.
  - `spiind`: `ixSA_WGP_BLK_ID`.
  - `sqind`: SQ debug/wave state registers such as `ixSQ_WAVE_STATUS`, PC, instruction, scratch, TTMP, `EXEC`, and interrupt words.
  - `didtind`: DIDT throttle/stall/EDC controls and counters for SQ, DB, TD, and TCP blocks.
- The file ends with `#endif`, so the include guard and earlier register blocks are outside this chunk.

Dependencies and integration role:
- This header depends only on the C preprocessor.
- It is likely included by AMDGPU GC 10.3.x driver implementation files and register accessor macros that combine register offsets with base-index metadata.
- The `mm*` and `ix*` prefixes distinguish direct/register-space offsets from indexed-register offsets; callers must use the correct access path.

Risks:
- These constants are hardware ABI: changing values or names can break register programming, diagnostics, power management, scheduling, or debug tooling.
- The repeated SDMA RLC blocks are highly pattern-based; copy/paste or generation errors would be hard to detect at compile time.
- Some symbols alias the same offset intentionally or at least visibly, e.g. `ixSQ_INTERRUPT_WORD_AUTO`, `ixSQ_INTERRUPT_WORD_ERROR`, and `ixSQ_INTERRUPT_WORD_WAVE` all map to `0x20c0`; users must know whether aliases represent different interpretations of the same register.
- This chunk lacks field masks/shifts, so consumers need companion headers for bit-level semantics.

Study notes:
- Treat this as generated or vendor-derived register-map data, not hand-authored driver logic.
- When tracing usage, search for exact symbols such as `mmSDMA3_RLC6_RB_CNTL`, `ixSQ_WAVE_STATUS`, or `ixDIDT_TCP_CTRL0`.
- For compiler/codegen study, this file is relevant as a large macro namespace and hardware ABI surface, but it contains no parsing, IR, or algorithmic implementation.
