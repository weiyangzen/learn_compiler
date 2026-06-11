# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_d.h

Source group: `group-001476-8f3b0e2140d5`
Grouped report: `Docs/researches/groups/group-001476-8f3b0e2140d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_d.h`

Purpose: this header is a flat register-address map for AMD GFX 7.2 hardware. It exposes `#define` constants that bind symbolic register names to MMIO/indirect register offsets, letting DRM/AMDGPU driver code program graphics, compute, queueing, memory, cache, and debug blocks without hardcoding numeric addresses.

Important symbols/configuration:
- Naming is block-oriented: `mm*` for memory-mapped registers and `ix*` for indexed debug/indirect register selectors.
- Color/depth pipeline coverage is extensive: `mmCB_*` for color buffer/blend state, `mmDB_*` for depth/stencil, `mmPA_*` for primitive assembly/scissor/viewport, `mmSPI_*` for shader interpolation/program state, and `mmVGT_*` for draw/geometry/tessellation control.
- Command processor and queueing are heavily represented: `mmCP_RB*`, `mmCP_HQD_*`, `mmCP_MQD_*`, `mmCP_*_UCODE_*`, `mmCP_EOP_*`, indicating support for ring buffers, HQD/MQD queue descriptors, firmware loading, and end-of-pipe signaling.
- Compute-specific programming surfaces are exposed through `mmCOMPUTE_*` registers, including dispatch dimensions, program pointers, resources, and user data.
- Performance/debug infrastructure is pervasive: many `*_PERFCOUNTER*`, `*_DEBUG*`, `*_STATUS*`, and thread-trace registers (`mmSQ_THREAD_TRACE_*`, `mmSPI_GDBG_*`), plus indirect debug indexes like `ixSQ_WAVE_*`, `ixVGT_DEBUG_REG*`, and `ixDIDT_*`.
- Memory/cache/shared-data control is present via `mmTCC_*`, `mmTCP_*`, `mmTA_*`, `mmTD_*`, `mmGDS_*`, and `mmSH_MEM_*`, covering cache policy, texture/data path, and global data share programming.

Dependencies:
- This file has no code-level dependencies beyond normal inclusion; it is pure preprocessor data.
- It implicitly depends on companion headers or source that know register field layouts and access mechanisms. This file gives offsets only, not bitfields, masks, or access helpers.
- Consumers must already understand which registers are valid for GFX 7.2 specifically; the header itself provides no runtime gating.

Integration role:
- Acts as ABI-like hardware metadata for low-level driver paths that emit register writes, configure engines, load microcode, manage queues, or read counters/debug state.
- Likely paired with per-register bitfield headers and ASIC-specific init/programming code. The repeated per-block/per-instance patterns make it suitable for generated inclusion into device-family-specific codepaths.

Risks:
- Misuse is easy because many names alias the same address (`mmCP_RB0_BASE` and `mmCP_RB_BASE`, `mmCP_RINGID` and `mmCP_PIPEID`, many `mmSQ_*` instruction decode aliases at `0x237f`); code must use the semantically correct alias.
- No type safety, access constraints, or field documentation are embedded here. Incorrect writes can silently program the wrong engine state.
- Hardware-family coupling is strict: using these offsets on a different ASIC revision would be a functional hazard.
- Large flat macro sets are hard to audit manually; collisions and near-duplicate names increase maintenance and review burden.

Study notes:
- Best read by subsystem clusters rather than linearly: `CB/DB/PA/SC/SPI/VGT` for graphics pipeline, `CP/COMPUTE/RLC` for scheduling and firmware, `SQ/TC*/GDS` for execution and memory hierarchy.
- The presence of replicated numbered registers (`*_0`..`*_15`, `SE0`..`SE3`, ring0/ring1/ring2) reflects hardware parallelism and multi-instance programming surfaces.
- This file is register inventory, not behavior. To understand semantics, pair a symbol here with the code that writes it and any matching field-definition header.
