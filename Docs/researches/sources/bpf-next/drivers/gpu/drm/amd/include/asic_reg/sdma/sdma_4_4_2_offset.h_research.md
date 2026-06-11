# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_offset.h

Source group: `group-001527-4aad122b6db8`
Grouped report: `Docs/researches/groups/group-001527-4aad122b6db8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_offset.h`

Purpose: version-specific SDMA register offset table for AMD DRM code. It is a pure macro header with no executable logic, mapping symbolic register names to 16-bit/word-style offsets within the `aid_sdma_insts_sdma0_sdmadec` block, annotated with base address `0x4980`.

Important symbols/configuration:
- Include guard: `_sdma_4_4_2_OFFSET_HEADER`.
- Per-register macros come in pairs: `regNAME` offset and `regNAME_BASE_IDX`, with every visible `BASE_IDX` set to `0`.
- Global/control space includes ucode, VM, status, power, clock, UTCL1, perf, RAS, and error registers such as `regSDMA_UCODE_ADDR`, `regSDMA_VM_CNTL`, `regSDMA_STATUS_REG`, `regSDMA_POWER_CNTL`, `regSDMA_UTCL1_*`, `regSDMA_ERROR_LOG`.
- Queue/ring register families are heavily patterned:
  - `GFX_*`
  - `PAGE_*`
  - `RLC0_*` through `RLC7_*`
- Each queue family exposes a near-identical programming surface: `RB_*`, `IB_*`, `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `WATERMARK`, `CSA_ADDR_*`, `PREEMPT`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, and `MIDCMD_DATA0..10` plus `MIDCMD_CNTL`.

Dependencies:
- No C includes or type dependencies in this file.
- Practical dependency is external code that interprets these macros as register offsets and combines them with the correct MMIO base for SDMA 4.4.2 hardware.
- This header does not define bitfields; it likely pairs with separate mask/shift headers elsewhere, but that is not shown here.

Integration role:
- Serves as a hardware-description layer between SDMA driver code and raw register addresses.
- The repeated `GFX/PAGE/RLCn` layouts suggest shared queue-management code can target different engines by swapping macro prefixes while preserving the same control flow.
- The comment `addressBlock: aid_sdma_insts_sdma0_sdmadec` matters: offsets are block-relative, not standalone absolute addresses.

Risks:
- Version lock: using this header against a different SDMA IP revision would silently program wrong registers.
- No typing or validation: all values are preprocessor constants, so misuse is compile-time invisible.
- `BASE_IDX` is uniformly `0` here; any caller assuming richer indexing semantics from other ASIC tables could mis-handle this block.
- The file is long and repetitive, which makes manual edits error-prone; consistency mistakes would be hard to spot by inspection.

Study notes:
- Read it by families, not linearly: global block first, then `GFX`, `PAGE`, then `RLC0-7`.
- The queue families reveal the SDMA programming model: ring buffer setup, indirect buffer setup, doorbells, context save area, preemption, and mid-command staging.
- `MIDCMD_DATA0..10` plus `MIDCMD_CNTL` appear per queue, indicating per-engine programmable mid-command state slots.
- Because there are offsets only, meaningful behavioral analysis requires the companion register field definitions and the call sites that read/write these macros.
