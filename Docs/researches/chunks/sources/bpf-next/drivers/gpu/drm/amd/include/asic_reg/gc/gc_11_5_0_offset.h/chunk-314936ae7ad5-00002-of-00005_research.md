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
