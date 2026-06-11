# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h/chunk-3081b2a78790-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h/chunk-3081b2a78790-00002-of-00003_research.md` |
| 3 | 524288-649495 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h/chunk-3081b2a78790-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3081b2a78790-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`

This header is an AMDGPU ASIC register-default table for GC 10.3.0 graphics hardware. The visible chunk contains only preprocessor constants: `#define mm..._DEFAULT 0x...`, grouped by generated `// addressBlock:` comments. It has a standard MIT-style AMD copyright/license block and an include guard `_gc_10_3_0_DEFAULT_HEADER`.

Important symbol patterns:
- `mmSDMA0_*_DEFAULT` and `mmSDMA1_*_DEFAULT`: default values for the two SDMA engines, including power/clock control, ring-buffer state, indirect-buffer state, doorbells, AQL, UTCL1, error/status, and RLC queues `RLC0` through `RLC7`.
- `mmGRBM_*_DEFAULT`: graphics register bus manager defaults, status/reset/trap/scratch/fence-related registers.
- `mmCP_*`, `mmCPC_*`, `mmCPF_*`, `mmCPG_*`: command processor, compute/graphics queue, ring buffer, interrupt, VMID, doorbell, MQD/HQD, preemption/suspend, and fetcher defaults.
- `mmVGT_*`, `mmPA_*`, `mmSPI_*`, `mmSQ*`, `mmSX_*`, `mmTA_*`, `mmTD_*`: graphics pipeline defaults for vertex/tessellation, primitive assembly, shader processor/interpolator, shader queue, texture/address units, and thread tracing.
- `mmGCVM_*`, `mmGCMC_*`, `mmUTCL1_*`: GPU virtual memory, L2/TLB, aperture, page-fault, invalidation engine, and context defaults.
- `mmDB_*`, `mmCB_*`, `mmGB_*`, `mmRMI_*`, `mmGCEA_*`, `mmGDS_*`, `mmTCP_*`: depth/color backend, graphics backend, memory interface, cache/event arbitration, global data share, and texture cache defaults.
- `mm..._USER_...` and `mmCC_GC_...` variants expose user/configuration-facing mirror defaults for some hardware state.

Dependencies are purely preprocessor-level. This file does not include other headers in the visible chunk and defines no functions, types, enums, structs, or inline logic. Its consumers are expected to include it alongside matching GC 10.3.0 register offset/mask headers and use these constants when initializing, resetting, validating, or documenting hardware register state.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. The numeric values encode reset/default register state for a specific AMD graphics IP version. Kernel driver code, diagnostic tooling, register dump decoders, or generated tables may rely on exact macro names and literal values.

Risks:
- Values are magic hardware constants; changing one without matching ASIC documentation can break GPU bring-up, queue scheduling, VM invalidation, power management, or debug tooling.
- The file is likely generated; manual edits may be overwritten or may diverge from sibling address/mask headers.
- Many families are repetitive across SDMA engines, VM contexts, invalidation engines, and viewports, so copy/paste mistakes are hard to spot.
- This chunk ends mid-definition at `mmPA_CL_VPORT_XOFFSET_15_DEFAULT`, so the file is incomplete here; do not assume final contents, closing guard, or later address blocks from this view.

Study notes: read this as a register-default catalog, not executable code. The `addressBlock` comments are the best navigation anchors. For analysis, compare macro families by subsystem: SDMA queues, CP/HQD rings, GCVM contexts/invalidation engines, shader state, and render backend defaults. Exact hexadecimal values matter more than control flow because there is no runtime behavior in this chunk.

### Chunk 2: `chunk-3081b2a78790-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`

This chunk is a generated-style AMD GPU register-default header for GC 10.3.0. It contains only preprocessor constants of the form `#define mm<REGISTER>_DEFAULT 0x...`, grouped by hardware `addressBlock` comments. The visible data is not executable logic; it is ABI/hardware-facing configuration metadata used by driver code that needs reset/default values for graphics core registers.

Important visible register families include pipeline/graphics state defaults (`PA_CL_*`, `SPI_*`, `SX_*`, `CB_COLOR*`, `DB_*`, `VGT_*`, `GE_*`), command processor and counters (`CP_*`, `SCRATCH_*`, `GRBM_*`), MES control (`CP_MES_*`), cache/interconnect blocks (`GUS_*`, `GL1*`, `GL2*`, `CH*`), performance counters and selectors (`*_PERFCOUNTER*`, `RLC_SPM_*`), RLC power/firmware/control registers (`RLC_*`, `RLC_RLCS_*`), hypervisor/SR-IOV-related registers (`*_HYP_*`, `RLC_GPU_IOV_*`, `GCMC_VM_FB_SIZE_OFFSET_VF*`), and SDMA2/SDMA3 engine defaults.

Most defaults are `0x00000000`, but nonzero constants are significant hardware reset assumptions. Examples visible here include `mmPA_SC_MODE_CNTL_1_DEFAULT 0x06000000`, `mmIA_MULTI_VGT_PARAM_DEFAULT 0x000000ff`, `mmGRBM_GFX_INDEX_DEFAULT 0xe0000000`, `mmCP_COHER_START_DELAY_DEFAULT 0x00000020`, `mmCP_DMA_CNTL_DEFAULT 0x00100020`, `mmCP_MES_CNTL_DEFAULT 0x40000000`, `mmGUS_*` arbitration/priority defaults, `mmGL2C_CTRL_DEFAULT 0xf37fff7f`, `mmRLC_CNTL_DEFAULT 0x00000001`, `mmRLC_DYN_PG_STATUS_DEFAULT 0xffffffff`, `mmRLC_GPU_IOV_VF_MASK_DEFAULT 0x7fffffff`, and repeated SDMA ring defaults such as `mmSDMA2_GFX_RB_CNTL_DEFAULT 0x80840000`.

Dependencies are purely macro-level: this file depends on consumers knowing the matching register address and bitfield headers for GC 10.3.0. The chunk itself does not include headers, declare types, or define bit masks. Correct interpretation requires pairing these `_DEFAULT` values with corresponding `mm...` register address definitions and `*_MASK`/`*_SHIFT` definitions elsewhere.

Integration role is likely low-level AMDGPU initialization, reset, golden-register programming, debugging, or register dump comparison. Driver code can use these constants to seed registers, validate hardware state, or document expected reset values per IP block. The `addressBlock` comments are important navigation anchors because they separate decode regions such as `gc_gfxudec`, `gc_cprs64dec`, `gc_rlcdec`, `gc_hypdec`, and SDMA blocks.

Risks are mostly maintenance and hardware-correctness risks. A single wrong hex literal can silently alter GPU behavior, power management, virtualization isolation, performance counter routing, or DMA queue setup. The file is also repetitive, so copy/paste or generation errors are hard to spot manually. Since this is a partial chunk, do not assume coverage of the whole header, include guards, generation provenance, or all SDMA3 definitions; the visible SDMA3 section is cut off at `mmSDMA3_EA_DBIT_ADDR_DATA_DEFAULT`.

Study notes: treat this as data, not logic. Focus on block boundaries, nonzero defaults, repeated channel patterns, and paired low/high address registers. For compiler or tooling work, this is a useful stress case for large macro tables, symbol extraction, duplicate-pattern detection, and preserving exact integer literals during preprocessing or header indexing.

### Chunk 3: `chunk-3081b2a78790-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h`

This chunk is a generated-style AMD GPU register-default header for GC 10.3.0 hardware. It contains only C preprocessor constants, mapping register-like names to reset/default 32-bit values. The chunk is a partial view of the file: it starts mid-definition and ends at the closing `#endif`.

Important symbols are grouped by address-block comments:

- `mmSDMA3_*_DEFAULT`: defaults for SDMA3 global state and queues, including GFX, PAGE, and RLC0-RLC7 ring buffers, indirect buffers, doorbells, polling, preemption, CSA addresses, and mid-command state. Most are zero, with notable nonzero control defaults such as `*_RB_CNTL_DEFAULT` (`0x80840000` for GFX/PAGE, `0x80040000` for RLC queues), `*_IB_CNTL_DEFAULT` (`0x00000100`), `*_RB_WPTR_POLL_CNTL_DEFAULT` (`0x00403000`), `*_RB_AQL_CNTL_DEFAULT` (`0x00004000`), and context-status defaults.
- `ixGC_CAC_*_DEFAULT` and `ixSE_CAC_*_DEFAULT`: chip/activity counter or power-accounting related defaults for graphics and shader engine CAC blocks. Weight registers mostly use `0x00010001` or `0x00000001`; accumulator and override registers default to zero.
- `ixGLB_*_SAMPLEDELAY_DEFAULT` and `ixSE_*_SAMPLEDELAY_DEFAULT`: SPM global and shader-engine sample delay defaults, all zero in this chunk.
- `ixRTAVFS_REG*_DEFAULT`: a dense indexed RTAVFS register table. Registers `0-127` alternate mostly `0x01000000` and `0x00000000`; later entries include specific nonzero tuning values such as `ixRTAVFS_REG134_DEFAULT`, `135`, `144`, `146`, `147`, `149-159`, `161`, and `162`.
- `ixSQ_WAVE_*_DEFAULT`: SQ wave debug/status register defaults, all zero here.
- `ixDIDT_*_DEFAULT`: DIDT throttling/stall/EDC defaults for SQ, DB, TD, and TCP blocks. These have repeated nonzero control patterns such as `CTRL0=0x0000ff00`, `CTRL1=0x00ff00ff`, `CTRL2=0x18800004`, stall patterns, EDC timer period `0x00003fff`, and zeroed status/counter defaults.

Dependencies are purely preprocessor-level: consumers include this header and reference the macros by exact generated names. This chunk has no functions, structs, includes, types, or runtime logic visible. It likely pairs with separate address, mask, or shift headers, but those are not shown here.

Integration role: these constants provide ABI/hardware-facing reset values for AMD DRM register programming, diagnostics, save/restore tables, or generated register metadata. The naming distinguishes memory-mapped `mm*` registers from indexed `ix*` registers and preserves hardware block organization through comments.

Risks: values are magic hardware constants, so accidental edits can silently break GPU initialization, power/throttling behavior, queue setup, debug register interpretation, or register table generation. Repeated queue blocks are highly copy-paste-like; off-by-one or inconsistent defaults across `RLC0-RLC7` would be hard to spot manually. Since this is likely generated, manual formatting or value changes may be overwritten or diverge from upstream hardware source data.

Study notes: treat this file as data, not algorithmic code. When reading it, compare related blocks by prefix: `GFX`, `PAGE`, and `RLCn` reveal SDMA queue class differences; `GC_CAC_WEIGHT`, `GC_CAC_ACC`, and `GC_CAC_OVRD` show the power/accounting model split into weights, accumulators, and overrides; DIDT sections show repeated throttling policy templates across GPU sub-blocks.
