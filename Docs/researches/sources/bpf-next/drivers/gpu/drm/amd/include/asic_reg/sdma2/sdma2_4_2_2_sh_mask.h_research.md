# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h/chunk-d7c487fc4855-00001-of-00002_research.md` |
| 2 | 262144-299694 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h/chunk-d7c487fc4855-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d7c487fc4855-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h`

**Purpose:**  
This is an AMD GPU SDMA2 register bitfield header for the `sdma2_sdma2dec` address block. It defines C preprocessor constants for register field shifts and masks, used to encode, decode, and update SDMA2 MMIO register values safely.

**Important symbols/configuration:**  
The file is entirely macro definitions following the pattern:

- `SDMA2_<REGISTER>__<FIELD>__SHIFT`
- `SDMA2_<REGISTER>__<FIELD>_MASK`

Major visible register groups include:

- Microcode and VM setup: `SDMA2_UCODE_ADDR`, `SDMA2_UCODE_DATA`, `SDMA2_VM_CNTL`, `SDMA2_VM_CTX_LO/HI`, `SDMA2_VM_CTX_CNTL`.
- Virtualization/SR-IOV controls: `SDMA2_ACTIVE_FCN_ID`, `SDMA2_VIRT_RESET_REQ`, `SDMA2_VF_ENABLE`, `SDMA2_GPU_IOV_VIOLATION_LOG`, `SDMA2_GPU_IOV_VIOLATION_LOG2`.
- Public register type bitmaps: `SDMA2_PUB_REG_TYPE0` through `TYPE3`, plus context register type maps.
- Power/clock/control: `SDMA2_POWER_CNTL`, `SDMA2_CLK_CTRL`, `SDMA2_CNTL`, `SDMA2_ULV_CNTL`.
- Status and debug: `SDMA2_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `ERROR_LOG`, `F32_CNTL`, `F32_COUNTER`.
- UTCL1/MMU-related fields: `SDMA2_UTCL1_CNTL`, watermarks, read/write status, invalidation, XNACK, timeout, page config.
- Ring buffer and indirect buffer contexts for multiple queues: `GFX`, `PAGE`, and `RLC0` through visible `RLC5`, each repeating RB/IB/control/status/doorbell/mid-command definitions.

**Dependencies:**  
No includes or type dependencies are visible. Consumers depend only on macro names and integer constants. The file has an include guard `_sdma2_4_2_2_SH_MASK_HEADER`.

**Integration role:**  
This header is ABI/binary-tooling relevant because the masks and shifts encode hardware register layout. AMDGPU driver code can combine these with register address headers and helper macros to program SDMA2 engines, configure queues, poll status, handle VM/UTCL1 faults, manage doorbells, and decode hardware state.

**Risks:**  
Incorrect values here would directly corrupt hardware register programming. Risks include wrong bit shifts, masks that overlap or omit fields, stale definitions versus the actual ASIC revision, and misuse of reserved bits. Several queue families share repeated layouts; copy-paste consistency is important. The chunk is partial and ends at `//SDM`, so later definitions and the closing include guard are not visible.

**Study notes:**  
Treat this as generated or register-spec-derived data, not hand-authored logic. When using a field, apply the mask after shifting and preserve unrelated bits in read-modify-write paths. Pay special attention to address fields with alignment shifts, such as `ADDR__SHIFT 0x2` or `0x5`, and to status fields whose masks cover multi-bit states rather than simple booleans.

### Chunk 2: `chunk-d7c487fc4855-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma2/sdma2_4_2_2_sh_mask.h`

Partial AMDGPU ASIC register bitfield header for SDMA2 4.2.2. This chunk defines C preprocessor constants for register field shifts and masks, mainly for RLC queue contexts 6 and 7, plus the tail of RLC5 mid-command control.

Important symbols are all `#define`s of the form `SDMA2_RLC<n>_<REGISTER>__<FIELD>__SHIFT` and `..._MASK`. Visible register groups cover ring buffer setup (`RB_CNTL`, `RB_BASE`, `RB_RPTR`, `RB_WPTR`, writeback and poll addresses), indirect buffer control (`IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_*`, `IB_SIZE`), context state (`CONTEXT_STATUS`, `PREEMPT`, `CSA_ADDR_*`), doorbell programming and diagnostics (`DOORBELL`, `DOORBELL_OFFSET`, `DOORBELL_LOG`, `STATUS`), AQL mode (`RB_AQL_CNTL`), watermark limits, dummy registers, minor pointer updates, and mid-command capture data/control (`MIDCMD_DATA0..8`, `MIDCMD_CNTL`).

The RLC6 and RLC7 definitions are structurally identical in this chunk, suggesting duplicated per-context register layouts. Address fields commonly enforce alignment through low-bit shifts/masks, for example `IB_BASE_LO__ADDR__SHIFT 0x5` with `0xFFFFFFE0L`, and several ring/doorbell/writeback addresses use shift `0x2` with masks ending in `...FCL`. `RB_CNTL` includes enable, size, swap, read-pointer writeback, privilege, and VMID fields. `CONTEXT_STATUS` exposes scheduling/preemption state bits such as `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.

Dependencies are purely preprocessor-level: this header supplies numeric constants consumed by AMDGPU SDMA register programming code elsewhere. It has no functions, types, includes, or runtime logic in the visible chunk. The trailing `#endif` shows this is the end of a guarded header, but the opening guard is outside the chunk.

Integration role: these masks and shifts are ABI/binary-tooling-relevant because they encode hardware register layout. Driver code can compose or decode 32-bit register values using these constants when initializing SDMA queues, polling write pointers, handling doorbells, managing indirect buffers, and inspecting context/preemption status.

Risks: any incorrect mask, shift, or register-context suffix would silently program the wrong hardware bits. The heavy repetition between RLC6 and RLC7 makes copy/paste drift a realistic maintenance risk. Address masks imply alignment requirements; callers must supply pre-shifted or properly aligned values according to the consuming macro conventions used elsewhere. The constants use `L`-suffixed literals, so code mixing signed/unsigned arithmetic should take care around full-width masks such as `0xFFFFFFFFL`.

Study notes: read this file as generated hardware metadata rather than hand-written logic. Compare register families by suffix first (`RLC6` vs `RLC7`), then by field names. For compiler or tooling research, this chunk is useful as an example of large macro-only headers where semantic structure is encoded in naming conventions, not AST-level declarations.
