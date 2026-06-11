## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h`
Purpose: macro-only register field metadata for the AMD SDMA 5.4.2.2 block. The file defines `__SHIFT` and `*_MASK` constants for packing, extracting, and testing bitfields in 32-bit hardware registers. This chunk is a partial view; it starts at the header guard and ends mid-definition list.

Important symbols/configuration:
- Global/public control registers: `SDMA5_VM_*`, `SDMA5_ACTIVE_FCN_ID`, `SDMA5_VIRT_RESET_REQ`, `SDMA5_VF_ENABLE`, `SDMA5_MMHUB_CNTL`, `SDMA5_POWER_CNTL`, `SDMA5_CLK_CTRL`, `SDMA5_CNTL`, `SDMA5_CHICKEN_BITS`, `SDMA5_GB_ADDR_CONFIG*`.
- Status/debug/perf/error groups: `SDMA5_STATUS_REG*`, `SDMA5_EDC_*`, `SDMA5_ERROR_LOG`, `SDMA5_PERFMON_CNTL`, `SDMA5_PERFCOUNTER*`, `SDMA5_GPU_IOV_VIOLATION_LOG*`, `SDMA5_ULV_CNTL`.
- MMU/translation cache controls: `SDMA5_UTCL1_*` covers invalidate control, xnack capture, timeout, page attributes, read/write FIFO state, and watermarks.
- Queue/context register families are mirrored across engines: `GFX_*`, `PAGE_*`, and `RLC0_*` through visible `RLC5_*`. Each family repeats ring-buffer, indirect-buffer, doorbell, CSA, preemption, watermark, and mid-command control fields.
- Register-type bitmap tables such as `SDMA5_CONTEXT_REG_TYPE*` and `SDMA5_PUB_REG_TYPE*` look like bitmaps describing which registers belong to saved/restored context or public register groups.

Dependencies:
- Direct dependency is only the C preprocessor; there are no functions, structs, or inline helpers in this chunk.
- Practical consumers must pair these masks with register address definitions and MMIO/read-modify-write code elsewhere; this file alone names fields but not register offsets or access routines.

Integration role:
- Serves as the ABI-adjacent contract between driver code and SDMA hardware programming sequences.
- Enables consistent bit manipulation for queue setup, VM configuration, context switching, doorbell handling, preemption, power gating, and fault/debug reporting.
- The repeated `GFX`/`PAGE`/`RLCn` layouts strongly suggest shared programming patterns across multiple SDMA queue/context types.

Risks:
- High copy/paste density across queue families increases the chance of silent divergence if one block is updated incorrectly.
- These constants are hardware-version-specific; using them with a different SDMA IP revision would misprogram registers without compile-time protection.
- Many masks reserve large bit ranges (`RESERVED*`); callers must preserve unknown bits and avoid composing raw literals.
- Partial chunk warning: the file ends mid-symbol list here, so later definitions and the closing `#endif` are not visible.

Study notes:
- Treat the file as a lookup table, not logic. The fastest way to read it is by subsystem: VM/virtualization, public control/status, UTCL1/MMU, then per-queue families.
- The naming convention is uniform: `REGISTER__FIELD__SHIFT` gives bit position, `REGISTER__FIELD_MASK` gives the field mask in register space.
- Repeated patterns across `GFX`, `PAGE`, and `RLCn` are useful for understanding queue programming templates and for spotting hardware features that exist on every engine.
