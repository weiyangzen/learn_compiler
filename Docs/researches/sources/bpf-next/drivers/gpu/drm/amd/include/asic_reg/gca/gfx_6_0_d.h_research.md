# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_d.h

Source group: `group-001474-951d22f7028e`
Grouped report: `Docs/researches/groups/group-001474-951d22f7028e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_d.h`

This header is a pure register map for AMD GFX6 graphics hardware. It exposes numeric register offsets as preprocessor macros, with a guard `GFX_6_0_D_H`, and contains no executable logic, types, or inline helpers. Its purpose is to let DRM/AMDGPU low-level code program hardware blocks by symbolic name instead of hard-coded addresses.

Important symbol groups are organized by hardware block prefix. `ix*` names cover indexed/debug-style registers such as `ixSQ_WAVE_*`, `ixVGT_DEBUG_REG*`, and `ixCLIPPER_DEBUG_REG*`. `mm*` names cover memory-mapped registers for major engines: command processor (`mmCP_*`), color buffer (`mmCB_*`), depth buffer (`mmDB_*`), geometry/raster backend (`mmGRBM_*`, `mmGB_*`), global data share (`mmGDS_*`), input assembler (`mmIA_*`), primitive assembler / scan converter (`mmPA_*`), run-list controller/power-gating (`mmRLC_*`), shader processor interface (`mmSPI_*`), shader queue/core (`mmSQ_*`, `mmSQC_*`), texture/cache blocks (`mmTA_*`, `mmTCA_*`, `mmTCC_*`, `mmTCP_*`, `mmTD_*`), and vertex geometry tessellator (`mmVGT_*`). Repeated families show hardware structure clearly: viewport/scissor arrays, shader stage program/resource/user-data registers, and many perf counter select/lo/hi triplets.

Dependencies are implicit rather than lexical: this file is meant to be included by other driver code that performs MMIO, packet construction, firmware loading, trap/debug handling, and pipeline state setup. It likely pairs with companion headers that define bitfields/masks for the same registers, but this file itself only supplies addresses. The values are effectively ABI-level constants between driver source and the ASIC.

Integration role is foundational. Any code setting up compute (`mmCOMPUTE_*`), shader binaries (`mmSPI_SHADER_PGM_*`), render targets (`mmCB_COLOR*`), depth/stencil state (`mmDB_*`), draw/dispatch state (`mmVGT_*`), or CP rings/IBs (`mmCP_RB*`, `mmCP_IB*`) will depend on these exact offsets. The final block marked “manually added from old sid.h” is especially notable because it documents that some entries were backfilled manually rather than coming from the main generated source.

Risks are mostly maintenance and correctness risks. There is no validation layer, so a wrong constant silently misprograms hardware. Several names intentionally alias the same address (`mmCP_RB0_*` vs `mmCP_RB_*`, many `mmSQ_*` opcode aliases at `0x237F`, thread-trace word aliases sharing `0x23B0/0x23B1`), which is useful but easy to misread as duplication bugs. The manually added tail entries are a higher-risk area because they may diverge from generated headers. This file is also architecture-specific: reuse outside GFX6 would be unsafe.

Study notes: read it by block rather than linearly. Start with CP, SPI/SQ, VGT, CB, and DB because they define most command submission and graphics-pipeline state. Watch the naming patterns: `_LO/_HI`, `_SELECT/_LO/_HI`, numbered arrays like `_0.._15`, and per-stage variants `VS/PS/GS/HS/LS/ES`. Treat this header as an address dictionary, not a semantic spec; the meaning of each register lives in the programming guide or matching mask/field headers, not here.
