## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_6_0_0_offset.h`
- Purpose: register offset map for the LSDMA 6.0.0 hardware block at base `0x45000`. It is a pure constant header: each `reg...` macro gives a register offset, and each companion `..._BASE_IDX` is `0`.
- Important symbols: global control/status (`regLSDMA_STATUS_REG`, `STATUS1/2/3/4`, `CNTL`, `CLK_CTRL`, `INT_CNTL`, `POWER_GATING`, `FREEZE`), UTCL1/MMU-facing state (`UTCL1_*`, `PHYSICAL_ADDR_*`), perf/error handling (`ECC_CNTL`, `ERROR_LOG`, `PERFCNT_*`, `EXCEPTION_STATUS`), and PIO debug/copy path registers.
- Queue model: two near-mirrored queue banks, `QUEUE0_*` and `QUEUE1_*`, each with ring-buffer, indirect-buffer, doorbell, preemption, context-status, watermark, and mid-command registers. That symmetry is central to any queue-management code.
- Dependencies/integration: meant to be paired with matching bitfield definitions when programming MMIO registers; consumers need another layer to read/write registers and compose bitfields. This file alone only gives addresses, not layout semantics.
- Integration role: hardware-version-specific contract for AMDGPU/LSDMA code. Selecting the wrong offset header would make MMIO hit the wrong registers even if field packing logic is correct.
- Risks: many offsets differ only slightly, so copy/paste mistakes across queue0/queue1 are easy; register families such as `RB_*`, `IB_*`, `DOORBELL_*`, and `MIDCMD_*` are especially error-prone. The header also embeds generation-specific surface area such as `VF_PIO_STATUS`, `GB_ADDR_CONFIG`, and both PF/VF PIO status paths, so it should not be mixed with 7.0.0 assumptions.
- Study notes: read this as a block map. First locate global control, then UTCL1/error/perf registers, then compare queue0 and queue1 side by side to understand scheduling/preemption flow.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_6_0_0_sh_mask.h`
- Purpose: bitfield definitions for LSDMA 6.0.0 registers. For each field, the header exposes `__SHIFT` and `..._MASK` macros used to encode/decode register values.
- Important symbols/configuration:
  - Microcode/error injection: `LSDMA_UCODE_*`, `LSDMA_ERROR_INJECT_*`.
  - Runtime state: `LSDMA_STATUS_REG`, `STATUS1/2/3/4`, `FREEZE`, `EXCEPTION_STATUS`.
  - Memory translation/cache controls: `LSDMA_UTCL1_*`, `PHYSICAL_ADDR_*`, `PAGE`, `XNACK`, timeout and invalidation registers.
  - Queue controls: `QUEUE{0,1}_RB_*`, `IB_*`, `DOORBELL_*`, `CONTEXT_STATUS`, `PREEMPT`, `MIDCMD_*`.
  - Performance/power knobs: `PERFCNT_*`, `POWER_GATING`, `CLK_CTRL`, `ULV_CNTL`, `CHICKEN_BITS*`.
- Dependencies/integration: semantically depends on the matching offset header; driver code needs both address macros and these masks/shifts to safely manipulate registers. The repeated `QUEUE0_*` / `QUEUE1_*` field sets mirror the mirrored offsets.
- Integration role: this is the ABI-level packing definition for MMIO programming. It controls how software interprets hardware status and composes control words, so any mismatch directly corrupts register semantics.
- Risks: reserved bits appear in many registers (`RESERVED`, `RESERVED0`, `Reserved`); writers must preserve or clear them exactly as hardware expects. Some fields are packed, non-word-aligned, or overlap dense status space (`UTCL1_*`, `STATUS*`, `PIO_COMMAND`), making mask/shift misuse a real hazard.
- Study notes: treat it as the semantic companion to the offset file. For review, focus first on fields that enable hardware behavior (`RB_ENABLE`, `IB_ENABLE`, `DOORBELL__ENABLE`, `UTC_L1_ENABLE`, interrupt enables), then on status/error bits used for recovery and debugging.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_0_0_offset.h`
- Purpose: LSDMA 7.0.0 register offset map for the same `lsdma0_lsdma0dec` block and base `0x45000`. Like the 6.0.0 offset header, it is constant-only and hardware-version-specific.
- Important symbols: the same broad families remain present: microcode/control/status, UTCL1/XNACK/page handling, error/perf/ECC, PIO path, and two mirrored queue banks. Queue0 and queue1 still expose RB/IB/doorbell/preempt/context/midcmd registers.
- Visible generation differences from 6.0.0:
  - `regLSDMA_DCC_CNTL` appears at `0x002d`.
  - `regLSDMA_VF_PIO_STATUS` is absent, and PIO/PF_PIO register placement changes.
  - `GB_ADDR_CONFIG` / `GB_ADDR_CONFIG_READ` are not present in this visible header.
  - Queue register ordering is reshuffled: e.g. `RB_WPTR_POLL_ADDR_*` now precedes `RB_RPTR_ADDR_*`, and doorbell/context/status ranges are packed differently.
- Dependencies/integration: consumers must use this header only with 7.0.0-compatible field definitions and register programming logic. Reusing 6.0.0 assumptions is unsafe because even when names match, offsets can move.
- Integration role: versioned MMIO contract for 7.0.0 ASICs. It preserves the high-level programming model while changing enough addresses that the generation split matters operationally.
- Risks: the lone `regLSDMA_GPU_IOV_VIOLATION_LOG_BASE_IDX` without a corresponding visible register offset stands out as an inconsistency worth checking in adjacent sources. More generally, similar naming across 6.0.0 and 7.0.0 can hide offset drift and missing registers.
- Study notes: compare this file against 6.0.0 by register family, not line-by-line. The fastest way to understand the delta is to inspect which names disappeared, which were added, and which queue/control blocks moved.
