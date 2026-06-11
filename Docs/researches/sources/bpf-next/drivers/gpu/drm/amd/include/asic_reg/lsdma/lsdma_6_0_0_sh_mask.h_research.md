# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_6_0_0_sh_mask.h

Source group: `group-001486-118dc6a85491`
Grouped report: `Docs/researches/groups/group-001486-118dc6a85491_research.md`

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
