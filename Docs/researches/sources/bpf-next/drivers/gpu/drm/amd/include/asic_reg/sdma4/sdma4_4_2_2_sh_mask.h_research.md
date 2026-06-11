# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h/chunk-b6f95aa2460d-00001-of-00002_research.md` |
| 2 | 262144-299694 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h/chunk-b6f95aa2460d-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b6f95aa2460d-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for the SDMA4 block, specifically the `sdma4_4_2_2` register set. It defines C preprocessor constants for register field shifts and masks, using the convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible content is data-only: no functions, structs, inline helpers, or includes beyond the header guard.

Important symbols are the SDMA4 public/control fields and queue-context register fields. Early definitions cover firmware/microcode access (`SDMA4_UCODE_ADDR`, `SDMA4_UCODE_DATA`, `SDMA4_UCODE_CHECKSUM`), VM context control (`SDMA4_VM_CNTL`, `SDMA4_VM_CTX_LO/HI`, `SDMA4_VM_CTX_CNTL`), virtualization/SR-IOV state (`SDMA4_ACTIVE_FCN_ID`, `SDMA4_VIRT_RESET_REQ`, `SDMA4_VF_ENABLE`, `SDMA4_GPU_IOV_VIOLATION_LOG*`), power/clock control (`SDMA4_POWER_CNTL`, `SDMA4_CLK_CTRL`, `SDMA4_POWER_CNTL_IDLE`, `SDMA4_ULV_CNTL`), command/status observation (`SDMA4_STATUS_REG`, `SDMA4_STATUS1_REG`, `SDMA4_STATUS2_REG`, `SDMA4_STATUS3_REG`), UTCL1/XNACK/page-fault handling, atomics, EDC/ECC counters, and performance counters.

The file also exposes repeated per-context register layouts for multiple SDMA queues/classes: `GFX`, `PAGE`, and `RLC0` through visible `RLC5`. These repeated groups define ring buffer control/base/read/write pointers, writeback addresses, indirect buffer control/base/size, context status, doorbell state/log/offset, CSA addresses, preemption, AQL control, minor pointer update, and mid-command save/restore fields. The repetition strongly suggests consumers can share programming logic across SDMA queue types while substituting the register prefix.

Dependencies are implicit. This header depends on AMDGPU driver code including it alongside matching register-address headers, likely one defining register offsets and another using these masks with read/modify/write helpers. The constants are pure macros with `L`-suffixed 32-bit hex masks, so callers must use correct integer widths and field-preparation helpers externally.

Its integration role is ABI/binary-tooling-adjacent hardware description: these constants encode the bit-level contract between the Linux AMDGPU driver and SDMA4 hardware. Incorrect values would directly affect firmware loading, ring setup, VM invalidation/XNACK behavior, power management, virtualization isolation, interrupt enablement, and debugging/status decoding.

Risks are mostly maintenance and correctness risks typical of generated hardware headers. Many masks contain reserved bits; writing reserved fields accidentally can cause hardware-specific failures. Several address fields require alignment implied by nonzero shifts, such as `*_ADDR_LO` with shift `0x2`, IB base low with shift `0x5`, and physical address low with shift `0xc`. Status fields mix single-bit flags and multi-bit state masks, so callers must mask and shift before comparison. The chunk ends mid-token at `//SDM`, so this is only a partial view and later register definitions are unavailable here.

Study notes: read this file as a register schema, not executable logic. Pair each `__SHIFT` with its matching `_MASK`; fields with identical masks across `GFX`, `PAGE`, and `RLC*` are good candidates for shared driver routines. Pay special attention to queue bring-up fields (`RB_ENABLE`, `RB_SIZE`, base pointers, doorbells), VM/UTCL1 invalidation and XNACK fields, and interrupt/preemption controls, because these are the places where bitfield mistakes most directly become hangs or isolation bugs.

### Chunk 2: `chunk-b6f95aa2460d-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU SDMA4 register bitfield header. It defines `#define` constants for shift positions and masks for SDMA RLC queue/register fields, focused here on `RLC6` and `RLC7`, with the tail of `RLC5_MIDCMD_CNTL` visible. The file ends with `#endif`, so this is the final chunk of the header.

Important symbols are grouped by register comment names such as `SDMA4_RLC6_RB_CNTL`, `SDMA4_RLC6_IB_CNTL`, `SDMA4_RLC6_CONTEXT_STATUS`, `SDMA4_RLC6_DOORBELL`, and equivalent `SDMA4_RLC7_*` definitions. Each field has a `__SHIFT` and usually a corresponding `_MASK`, for example `SDMA4_RLC6_RB_CNTL__RB_ENABLE__SHIFT` with `SDMA4_RLC6_RB_CNTL__RB_ENABLE_MASK`. These constants are intended for low-level register packing/unpacking in AMD SDMA ring-buffer, indirect-buffer, doorbell, preemption, watermark, and mid-command state handling.

Dependencies are implicit C preprocessor usage only; this chunk contains no includes, functions, structs, enums, or runtime logic. It depends on consumers knowing the register addresses from companion headers and applying these masks/shifts correctly when reading or writing MMIO/register values.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use it to configure SDMA RLC ring buffers (`RB_BASE`, `RB_RPTR`, `RB_WPTR`, writeback addresses), indirect buffers (`IB_BASE_*`, `IB_SIZE`, `IB_CNTL`), doorbells, VMID/privilege fields, AQL packet handling, preemption, and context status checks for RLC queues 6 and 7.

Risks are mainly correctness and synchronization risks from stale or mismatched generated constants. A wrong mask or shift can silently program the wrong hardware bits. Address-like fields show alignment constraints through masks/shifts, such as low address fields shifted by `0x2` or `0x5`; callers must preserve those alignments. The `RLC6` and `RLC7` blocks are highly repetitive, so copy-generation errors would be hard to notice manually.

Study notes: treat this file as register metadata rather than application logic. The naming pattern is consistent: `SDMA4_<queue>_<register>__<field>__SHIFT` and `..._<field>_MASK`. When studying consumers, search for these symbols or the register names to see how AMDGPU composes field values and which queues are enabled for this ASIC variant.
