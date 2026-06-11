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
