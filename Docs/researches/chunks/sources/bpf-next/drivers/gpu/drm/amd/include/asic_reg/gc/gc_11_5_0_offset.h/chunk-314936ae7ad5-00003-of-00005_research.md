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
