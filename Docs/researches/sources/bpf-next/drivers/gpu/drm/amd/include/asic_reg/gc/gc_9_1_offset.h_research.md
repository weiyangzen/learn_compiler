# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h/chunk-91ad72d29900-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h/chunk-91ad72d29900-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h/chunk-91ad72d29900-00003-of-00004_research.md` |
| 4 | 786432-787072 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h/chunk-91ad72d29900-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-91ad72d29900-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`

This chunk is the start of an AMDGPU ASIC register offset header for GC 9.1 graphics hardware. It contains only preprocessor constants: register names mapped to numeric MMIO/register offsets plus paired `_BASE_IDX` values, almost all `0`. The header is guarded by `_gc_9_1_OFFSET_HEADER` and carries the AMD permissive license.

Important symbols are grouped by generated comments naming hardware address blocks and base addresses. Visible blocks include `gc_grbmdec`, `gc_cpdec`, `gc_padec`, `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`, `gc_ea_gceadec2`, `gc_rmi_rmidec`, `gc_dbgu_gfx_dbgudec`, `gc_utcl2_*`, `gc_ea_gceadec`, `gc_tcdec`, and `gc_shdec`. The constants cover GRBM status/control, CP command processor state, VGT/PA pipeline setup, SQ/SQC shader queues and thread trace words, SPI shader/program/user-data registers, GDS, DB/CB/RB render backend registers, VM context/page-table/invalidation registers, memory aperture controls, texture/cache blocks, and compute dispatch registers.

Dependencies are purely textual C preprocessor dependencies. Consumers are expected to include this header and use names such as `mmGRBM_STATUS`, `mmCP_STAT`, `mmSQ_CONFIG`, `mmVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32`, `mmSPI_SHADER_PGM_LO_PS`, or `mmCOMPUTE_PGM_RSRC1` when issuing register reads/writes through AMDGPU register access helpers. This file does not define bit fields, masks, functions, structs, or access policy; companion headers usually provide field masks/shifts, but they are not visible here.

The integration role is ABI/binary-tooling relevant because these numeric offsets must match the hardware register map for GC 9.1. Driver initialization, ring setup, VM programming, shader dispatch, performance/debug tooling, reset handling, and fault reporting may depend on these exact constants. Several symbolic aliases intentionally share an address, for example `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` at `0x01c0`, many SQ instruction decode/debug names at `0x037f`, and thread-trace word variants at `0x03b0`/`0x03b1`.

Risks are mainly correctness and generation drift. A wrong offset can silently program the wrong hardware register. Repeated offsets are not necessarily bugs, so duplicate-value linters need hardware-map awareness. The visible chunk ends mid-definition at `mmCOMPUTE_STATIC_THREAD_MGMT_SE3_BASE_IDX`, so the file is incomplete in this prompt and later register definitions or the closing include guard are unavailable here.

Study notes: read this as a generated register map, not hand-written logic. The address-block comments are the best navigation aid. Pair each `mm*` register offset with its corresponding field-definition header before interpreting bit contents. For compiler or binary-tooling work, these constants are useful as stable symbolic names for decoding AMDGPU command streams, MMIO traces, register dumps, and shader/compute setup sequences.

### Chunk 2: `chunk-91ad72d29900-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 9.1 hardware. It defines `#define` constants mapping register symbolic names to MMIO/register offsets, plus matching `*_BASE_IDX` constants that select the register base aperture/index. The visible portion is purely declarative: no functions, structs, includes, or conditional compilation appear in this chunk.

Important symbol groups visible:

- Compute dispatch/control registers: `mmCOMPUTE_RESTART_X/Y/Z`, `mmCOMPUTE_THREAD_TRACE_ENABLE`, `mmCOMPUTE_DISPATCH_ID`, `mmCOMPUTE_USER_DATA_0` through `_15`.
- Command processor / queue registers under `gc_cppdec`: `mmCP_RB*_BASE`, `mmCP_RB*_CNTL`, read/write pointers, doorbell ranges, interrupt control/status, VMID state, program counter starts, context control, and UTCL1 error/status registers.
- Scheduler/MQD/HQD queue management: `mmCP_RB_DOORBELL_CONTROL_SCH_*`, `mmCP_GFX_MQD_*`, `mmCP_HQD_*`, `mmCP_MQD_*`.
- Shader processor/interpolator and CU reservation registers: `mmSPI_*`, including compute queue reset and CU resource reservation entries.
- Power/reliability/control blocks: `mmDIDT_*`, `mmGC_CAC_*`, `mmGC_DIDT_*`, `mmGC_EDC_*`, `mmRAS_*`.
- Texture/cache/watchpoint-related registers: `mmTCP_WATCH*`, `mmTCP_UTCL1_*`, `mmTCP_PERFCOUNTER_*`.
- GDS state allocation by VMID: `mmGDS_VMID0_BASE/SIZE` through `VMID15`, `mmGDS_GWS_VMID*`, `mmGDS_OA_VMID*`, reset controls, and context-switch counters.
- Graphics context registers under `gc_gfxdec0`: DB/CB/PA/VGT/SPI/SX state, viewport/scissor arrays, depth/stencil/color buffer state, blend controls, streamout, tessellation, rasterization, and render target state.
- User/data and statistics registers under `gc_gfxudec`: EOP fence/data addresses, primitive counters, pipe stats, scratch registers, atomic preop registers, semaphore/wait registers, coherency and DMA registers.

Dependencies are implicit: consumers must use the exact AMDGPU register access conventions that understand `mm...` offsets and `*_BASE_IDX`. The chunk itself depends on no C declarations, but its correctness depends on matching hardware documentation and sibling headers that likely define bitfields/masks for these offsets.

Integration role: this file provides ABI-like constants for low-level AMDGPU driver code, firmware setup, command processor programming, queue initialization, graphics pipeline state emission, diagnostics, RAS, and MMIO access. The `BASE_IDX` split is important because many offsets are reused across address spaces; visible examples include base index `0` for CP/SPI/GDS/RAS-style blocks and base index `1` for graphics context/user register ranges.

Risks:

- Register values are hardware contracts. Any incorrect offset or base index can cause writes to the wrong GPU register.
- Several aliases share the same offset, such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`, `mmCP_RINGID`/`mmCP_PIPEID`, and `mmCP_HQD_DMA_OFFLOAD`/`mmCP_HQD_OFFLOAD`; tooling must preserve aliases rather than deduplicate blindly.
- The chunk starts and ends mid-file, so guard macros, includes, license text, and later constants are not visible.
- Repeated numbered register families are vulnerable to off-by-one mistakes in generated tables or manual consumers.

Study notes: read these constants as register-address vocabulary, not behavior. For usage, search call sites for representative names like `mmCP_RB_DOORBELL_CONTROL`, `mmCP_HQD_ACTIVE`, `mmPA_SC_RASTER_CONFIG`, or `mmCB_COLOR0_BASE`. Pair this offset header with corresponding mask/shift headers before interpreting register fields.

### Chunk 3: `chunk-91ad72d29900-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 9.1 hardware. It contains only preprocessor constants mapping register names to numeric offsets, plus paired `*_BASE_IDX` constants, almost all set to `1`. The visible region spans command processor, graphics pipeline, performance counters, RLC, power/clock gating, virtualization/IOMMU, hypervisor, CAC, SQ debug, and DIDT indirect register spaces.

Important symbol families include `mmCP_*` command processor registers for DMA, IB buffers, coherency, metadata, draw/dispatch/index state, and completion/status; `mmVGT_*`, `mmPA_*`, `mmSQ_*`, `mmSPI_*`, `mmDB_*`, `mmGDS_*` graphics pipeline registers; large `*_PERFCOUNTER*_LO/HI` and `*_PERFCOUNTER*_SELECT` groups for perf counter data and selector configuration; `mmRLC_*` registers for run-list/control firmware, power gating, safe mode, SMU communication, SPM perfmon, SRM, load balancing, and UTCL1/UTCL2 status; `mmCGTS_*` and `mmCGTT_*` clock/power gating controls; `mmMC_VM_*`, `mmVM_*`, and `mmRLC_GPU_IOV_*` virtualization/IOMMU/SR-IOV controls; and `ix*` indirect-address spaces such as `ixGC_CAC_*`, `ixSE_CAC_*`, `ixSQ_*`, and `ixDIDT_*`.

The comments divide the register map into address blocks, for example `gc_perfddec`, `gc_perfsdec`, `gc_rlcpdec`, `gc_pwrdec`, `gc_hypdec`, `gccacind`, `sqind`, and `didtind`, each with a visible base address comment. The constants themselves are register indices like `0x3000`, `0x4c00`, or `0x5b51`; consumers elsewhere likely combine these symbolic offsets with AMDGPU register access macros and the base-index metadata.

There are no functions, structs, includes, or executable logic in this chunk. Its dependencies are implicit: C preprocessor inclusion by AMDGPU GC 9.1 code, and consistency with companion mask/shift headers and register access helpers not shown here.

Integration role is ABI-adjacent hardware description: driver code can refer to stable symbolic names instead of hard-coded MMIO/indirect register numbers. The duplicate aliases are significant, such as `mmCP_HYP_PFP_UCODE_ADDR` and `mmCP_PFP_UCODE_ADDR` sharing `0x5814`, or several `ixSQ_INTERRUPT_WORD_*` names sharing `0x20c0`; these likely preserve naming compatibility for different access contexts or documentation names.

Main risks are silent hardware breakage from incorrect offsets, alias misuse, or editing generated constants by hand. The partial chunk also starts and ends mid-file, so include guards, generation comments, earlier/later address blocks, and companion definitions are not visible. Study this as a register map: identify prefix families first, then correlate specific constants with the driver paths that program perf counters, RLC firmware/power management, GPU virtualization, or shader debugging.

### Chunk 4: `chunk-91ad72d29900-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`

This chunk is the tail of an AMDGPU ASIC register offset header for the GC 9.1 graphics block. It contains preprocessor constants mapping named indexed registers to numeric offsets.

Important visible symbols:

- `ixDIDT_SQ_STALL_EVENT_COUNTER` = `0x00a0`
- `ixDIDT_DB_STALL_EVENT_COUNTER` = `0x00a1`
- `ixDIDT_TD_STALL_EVENT_COUNTER` = `0x00a2`
- `ixDIDT_TCP_STALL_EVENT_COUNTER` = `0x00a3`
- `ixDIDT_DBR_STALL_EVENT_COUNTER` = `0x00a4`

These names indicate DIDT stall event counter registers for several GPU sub-blocks: SQ, DB, TD, TCP, and DBR. The immediately preceding visible line appears to end another macro/value definition with offset `0x009f`, but the symbol name is truncated in this chunk, so it should not be treated as fully known from this view.

Dependencies and integration role:

- This is a C preprocessor header with no executable logic.
- It is intended to be included by AMDGPU driver code or generated register-access helpers that need symbolic register offsets for GC 9.1 hardware.
- The `#endif` closes an include guard or conditional region defined earlier in the file, not visible in this chunk.

Risks and study notes:

- These constants are ABI/hardware-interface relevant: changing values or names can break low-level register programming.
- The file appears generated or table-like; edits should preserve formatting and numeric sequencing.
- Because only the file tail is visible, do not infer the include guard name, full register namespace, or whether these offsets are MMIO, indexed, or indirect-register offsets beyond the `ix` naming convention visible here.
