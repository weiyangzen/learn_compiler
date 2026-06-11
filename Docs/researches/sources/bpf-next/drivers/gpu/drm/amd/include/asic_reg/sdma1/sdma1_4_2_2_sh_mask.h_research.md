# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h/chunk-539119f3edfa-00001-of-00002_research.md` |
| 2 | 262144-299694 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h/chunk-539119f3edfa-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-539119f3edfa-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h`

This chunk is a generated AMDGPU hardware register bitfield header for the SDMA1 4.2.2 block, specifically the `sdma1_sdma1dec` address block. It defines preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, types, includes, or runtime logic in the visible code.

Important symbol groups include microcode access registers (`SDMA1_UCODE_ADDR`, `SDMA1_UCODE_DATA`, `SDMA1_UCODE_CHECKSUM`), VM/context controls (`SDMA1_VM_CNTL`, `SDMA1_VM_CTX_*`, `SDMA1_ACTIVE_FCN_ID`, `SDMA1_VF_ENABLE`, `SDMA1_VIRT_RESET_REQ`), public register type bitmaps (`SDMA1_PUB_REG_TYPE0..3`), context register type bitmaps (`SDMA1_CONTEXT_REG_TYPE0..3`), engine control/status registers (`SDMA1_CNTL`, `SDMA1_STATUS_REG`, `SDMA1_STATUS1_REG`, `SDMA1_STATUS2_REG`, `SDMA1_STATUS3_REG`), UTCL1/MMU-related fields, power/clock controls, error/EDC/perf counters, GPU IOV violation logs, and queue/ring programming fields.

The visible queue/register programming groups repeat the same layout across `GFX`, `PAGE`, and `RLC0` through `RLC5`: ring buffer control/base/read/write pointers, writeback pointer address, indirect buffer control/base/size/offset, skip/preempt/context status, doorbell configuration/log/offset, watermark, CSA address, AQL control, minor pointer update, and mid-command data/control fields. This repetition strongly suggests generated register definitions for multiple SDMA queue contexts.

Dependencies are implicit rather than expressed: consumers must pair these masks/shifts with companion register offset headers and AMDGPU register read/write helpers elsewhere. These macros are ABI/binary-tooling relevant because they encode the exact hardware bit layout expected by the SDMA engine and firmware-facing driver code.

Risks are mostly around correctness and misuse. A wrong mask or shift can cause bad MMIO programming, broken SDMA rings, VM faults, power-management bugs, interrupt misconfiguration, or virtualization isolation issues. Reserved fields are explicitly named in many places and should not be written casually. Several address fields encode alignment by masking off low bits, such as shifts of `0x2`, `0x5`, or `0xc`; callers need to preserve those alignment requirements. The chunk ends abruptly at `//SDM`, so the include guard closure and remaining register definitions are not visible here.

Study notes: treat this as hardware source-of-truth data, not hand-authored control flow. The most useful way to read it is by register family: global SDMA controls first, then diagnostics/perf/VM/UTCL1, then per-queue ring and IB programming blocks. When tracing driver behavior, search for these macro names in SDMA setup, reset, ring initialization, VM fault handling, and doorbell programming code.

### Chunk 2: `chunk-539119f3edfa-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h`

Partial view of an AMD GPU SDMA1 v4.2.2 register bitfield header. This chunk defines preprocessor `#define` constants for register field shifts and masks, mostly for SDMA1 RLC rings 6 and 7, with the tail of RLC5 `MIDCMD_CNTL` and the file-closing `#endif`.

Important symbols are grouped by hardware register comment names such as `SDMA1_RLC6_RB_CNTL`, `SDMA1_RLC6_IB_CNTL`, `SDMA1_RLC6_CONTEXT_STATUS`, `SDMA1_RLC6_DOORBELL`, and their `RLC7` equivalents. Each field has a `__SHIFT` and usually a corresponding `_MASK`, e.g. `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `CMD_VMID`, `SELECTED`, `IDLE`, `EXCEPTION`, `PREEMPTED`, `AQL_ENABLE`, and `MIDCMD_DATA0` through `MIDCMD_DATA8`.

The visible content has no functions, structs, includes, or executable logic. Its dependency surface is the C preprocessor: driver code can include this header and combine these masks/shifts with register read/write helpers. The values encode ABI-like hardware interface details, including ring buffer base/pointer layout, indirect buffer addressing, doorbell state, context-switch/preemption status, watermark limits, AQL controls, and mid-command save/restore data registers.

Integration role: this file provides named bitfield constants for AMDGPU SDMA1 register programming. The near-identical RLC6 and RLC7 blocks indicate repeated per-RLC queue/register layouts, enabling driver code to configure or inspect each queue using stable symbolic names instead of hard-coded bit positions.

Risks: these constants must exactly match the hardware specification; an incorrect mask or shift can corrupt register programming. Address fields have alignment encoded in masks/shifts, such as low address masks ending in `...FFFC` or `...FFE0`, so callers must preserve required alignment. Some fields are multi-bit status/configuration fields, not booleans, despite sharing the same naming style. Because this is a partial chunk, surrounding include guards, generated-file comments, register offset definitions, and consumers are not visible.

Study notes: read each register group as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. RLC6 and RLC7 are structurally parallel, so comparing their constants is useful for spotting generated-register consistency. The `MIDCMD_*` registers expose raw 32-bit data slots plus a control word with `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`, suggesting command state capture around preemption or split execution.
