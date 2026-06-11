# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h/chunk-198d326845b6-00001-of-00002_research.md` |
| 2 | 262144-336431 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h/chunk-198d326845b6-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-198d326845b6-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h`

**Purpose:** This is a generated-style AMDGPU SDMA 4.4.2 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for SDMA hardware registers so driver code can compose, extract, and test individual fields in 32-bit MMIO/register values.

**Important symbols/configuration:** The file is guarded by `_sdma_4_4_2_SH_MASK_HEADER` and contains only preprocessor constants. Visible groups cover public SDMA registers, context register type maps, queue/context state, VM/MMHUB virtualization fields, ring buffer and indirect buffer controls, doorbells, preemption, power/clock controls, performance counters, UTCL1 translation/XNACK/page fault controls, RAS/ECC status, and repeated queue families: `SDMA_GFX_*`, `SDMA_PAGE_*`, and `SDMA_RLC0_*` through partial `SDMA_RLC4_*`. Each register field follows the pattern `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.

**Dependencies:** This header has no includes and no executable logic. Its consumers depend on naming consistency with sibling register-address headers and AMDGPU helper macros that likely combine masks/shifts when programming registers. The `L` suffix on masks makes constants long integer literals, which matters for C macro arithmetic.

**Integration role:** In the AMD DRM driver, this file is ABI/binary-tooling-relevant because wrong masks or shifts would cause the kernel to write incorrect hardware bit patterns. It is part of the ASIC-specific register description layer for SDMA 4.4.2 and is meant to be included by implementation code that initializes SDMA engines, manages queues, handles virtualization/SR-IOV state, reads status/error registers, and configures power/performance behavior.

**Risks:** The file is highly mechanical and easy to corrupt with manual edits. Several register layouts contain reserved fields; callers must preserve reserved bits when doing read-modify-write. Many address fields are shifted or aligned, e.g. `ADDR` or `OFFSET` fields starting at bit 2 or 5, so passing raw byte addresses without matching hardware alignment would truncate low bits. Repeated GFX/PAGE/RLC queue blocks share layouts; copy-paste changes must remain synchronized. The chunk ends mid-definition at `SDMA_RLC4_RB_CNTL__RB_PRIV_MASK`, so the visible file is incomplete.

**Study notes:** Read this as a hardware contract, not application logic. Start by grouping macros by register prefix, then map each field’s mask width and shift to the register semantics. Pay special attention to queue control registers (`*_RB_CNTL`, `*_IB_CNTL`), status/error paths (`SDMA_STATUS*`, `SDMA_RAS_STATUS`, `SDMA_GPU_IOV_VIOLATION_LOG*`), and interrupt enables in `SDMA_CNTL`, since these are likely central to SDMA bring-up, debugging, and fault handling.

### Chunk 2: `chunk-198d326845b6-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for SDMA 4.4.2 RLC ring contexts. It defines C preprocessor constants for register field shifts and masks, with no functions, structs, includes, or executable logic visible. The visible portion covers `SDMA_RLC4` through `SDMA_RLC7`, ending at the file’s `#endif`.

Important symbol families are repeated per RLC instance:

- Ring buffer control and pointers: `SDMA_RLC{4..7}_RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_WPTR`, high pointer variants, and write-pointer polling controls.
- Read-pointer writeback: `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, including `RPTR_WB_IDLE` and address masks.
- Indirect buffer handling: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`.
- Context/preemption state: `CONTEXT_STATUS`, `PREEMPT`, `SKIP_CNTL`, `CSA_ADDR_LO/HI`.
- Doorbell integration: `DOORBELL`, `DOORBELL_LOG`, `DOORBELL_OFFSET`.
- Watermark and status: `WATERMARK`, `STATUS`.
- AQL and mid-command state: `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `MIDCMD_DATA0` through `MIDCMD_DATA10`, `MIDCMD_CNTL`.

The constants follow the AMD register header convention: each field has a `__SHIFT` and usually a corresponding `_MASK`. Consumers can compose register values by shifting field values into position and masking against the provided bit ranges. Address-related fields show hardware alignment constraints, for example low address masks like `0xFFFFFFFCL` imply 4-byte alignment, while `IB_BASE_LO__ADDR_MASK 0xFFFFFFE0L` implies 32-byte alignment.

Dependencies are implicit: this header is meant to be included by AMDGPU SDMA driver code or other ASIC register access layers that know the register offsets elsewhere. This file provides field layout only, not MMIO addresses or access helpers.

Integration role: these definitions are ABI/binary-tooling-relevant because they encode hardware register layouts. Incorrect masks or shifts would cause the driver to program SDMA rings, doorbells, IBs, VMIDs, preemption, or writeback addresses incorrectly.

Risks and caveats:

- The chunk begins mid-definition, so context for the preceding `SDMA_RLC4_RB_CNTL` field is incomplete.
- The repeated RLC4-RLC7 blocks appear mechanically identical; edits must preserve per-instance names exactly.
- Masks use `L` suffixes; downstream code should avoid signed-width surprises when combining with wider integer types.
- No validation logic exists here. Callers must ensure values fit masks before shifting/writing.
- Hardware semantics are not documented in this chunk beyond field names, so behavior such as `SPLIT_STATE`, `F32_POLL_ENABLE`, or `SWITCH_INSIDE_IB` must be confirmed from hardware docs or consuming code.

Study notes: read this as a hardware bitfield map, not normal application code. The useful pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. The main conceptual groups are SDMA ring setup, pointer polling/writeback, IB execution, context status/preemption, doorbells, and mid-command capture state.
