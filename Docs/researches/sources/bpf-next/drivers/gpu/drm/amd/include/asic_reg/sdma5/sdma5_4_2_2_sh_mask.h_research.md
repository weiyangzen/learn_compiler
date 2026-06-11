# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h/chunk-fc77ce866b4c-00001-of-00002_research.md` |
| 2 | 262144-299694 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h/chunk-fc77ce866b4c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fc77ce866b4c-00001-of-00002`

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

### Chunk 2: `chunk-fc77ce866b4c-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU SDMA5 register bitfield header. It defines C preprocessor constants for register field shifts and masks, specifically for SDMA5 RLC queues 6 and 7, plus the tail of RLC5 `MIDCMD_CNTL`. These symbols are intended for low-level MMIO register programming where driver code composes or extracts hardware register fields.

Important symbols are grouped by register comments such as `//SDMA5_RLC6_RB_CNTL` and `//SDMA5_RLC7_IB_CNTL`. Each field has a `__SHIFT` and `__MASK` macro, for example `SDMA5_RLC6_RB_CNTL__RB_ENABLE__SHIFT` with `SDMA5_RLC6_RB_CNTL__RB_ENABLE_MASK`. The visible register groups cover ring buffer control/base/read/write pointers, write-pointer polling, read-pointer writeback addresses, indirect buffer control/base/size, context status, doorbells, watermarks, CSA addresses, preemption, AQL control, minor pointer update, and mid-command data/control registers.

The RLC6 and RLC7 definitions are structurally identical in this chunk, suggesting replicated per-queue hardware programming interfaces. Notable configuration fields include `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RB_VMID`, `IB_ENABLE`, `CMD_VMID`, `DOORBELL__ENABLE`, `DOORBELL_OFFSET`, `AQL_ENABLE`, and `IB_PREEMPT`. Address fields commonly split low/high dwords and encode alignment constraints through masks such as `0xFFFFFFFCL` or `0xFFFFFFE0L`.

Dependencies are implicit: this header provides macros only and has no functions, types, includes, or runtime logic in the visible chunk. It depends on consumers using matching register address definitions elsewhere and applying these masks consistently with the AMD SDMA5 hardware ABI. The trailing `#endif` indicates this is the end of a guarded header, but the guard name is not visible.

Integration role is hardware-definition support for the AMD DRM driver. Code that initializes or manages SDMA RLC rings likely uses these constants with register read/write helpers to configure DMA queues, indirect buffers, doorbells, context switching, polling, and preemption behavior.

Risks are mostly ABI and correctness risks: wrong masks or shifts would silently program incorrect hardware bits. Alignment-sensitive fields such as `IB_BASE_LO`, `RB_RPTR_ADDR_LO`, `DOORBELL_OFFSET`, and CSA/poll addresses require callers to pre-align values before shifting or masking. Since the file is macro-only, there is no type checking, range checking, or protection against combining fields from the wrong RLC instance.

Study notes: treat this as generated register metadata, not hand-written control flow. Compare RLC6 and RLC7 as repeated register banks, and focus on field naming patterns: `RB_*` for ring buffer state, `IB_*` for indirect buffer execution, `DOORBELL*` for queue notification, `CONTEXT_STATUS` for scheduling/preemption state, and `MIDCMD_*` for mid-command capture or replay state.
