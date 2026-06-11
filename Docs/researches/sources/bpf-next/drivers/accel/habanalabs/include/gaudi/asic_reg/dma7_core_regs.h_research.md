# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma7_core_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma7_core_regs.h`
- Purpose: auto-generated register offsets for `DMA7_CORE` at base `0x5E0000`; this is the last DMA core header visible in the prompt.
- Important symbols/configuration: same execution-engine pattern as DMA2-DMA6: config, base pointers, transfer extents/strides, `COMMIT`, completion writeback, protection/security, read/write outstanding and cache/user control, rate limiting, error registers, status, and debug counters/memory.
- Dependencies: preprocessor-only constants; no local types, enums, or inline helpers.
- Integration role: final per-engine mapping needed to drive DMA7 data movement and read back fault/debug state.
- Risks: since `dma7_qm_regs.h` is not present in the prompt, avoid assuming queue-manager coverage from this subset alone; within this file, the main hazard remains silent misuse of engine-specific offsets.
- Study notes: as with the other core headers, the real value is in recognizing the programming sequence implied by the register order and the one-to-one reuse of the `DMA_CORE` prototype across engine instances.
