# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma2_core_regs.h

Source group: `group-000988-9797cf90a62a`
Grouped report: `Docs/researches/groups/group-000988-9797cf90a62a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/dma2_core_regs.h`
- Purpose: auto-generated register definitions for the `DMA2_CORE` engine at base `0x540000`; this block looks like the actual DMA execution unit rather than its queue manager.
- Important symbols/configuration: `CFG_0/1`, `LBW_MAX_OUTSTAND`, source/destination base address registers, multi-dimensional transfer sizing via `SRC_TSIZE_*`, `SRC_STRIDE_*`, `DST_TSIZE_*`, `DST_STRIDE_*`, launch via `COMMIT`, completion writeback via `WR_COMP_*`, protection/security via `PROT`, `SECURE_PROPS`, `NON_SECURE_PROPS`, read/write QoS and inflight throttles, rate limiters, error reporting, status, and debug-memory/debug-counter registers.
- Dependencies: no code-level dependencies besides the C preprocessor; consumers need matching bitfield definitions elsewhere and low-level MMIO helpers.
- Integration role: this header anchors descriptor programming for DMA2 data movement, including tensor/strided transfers and completion signaling.
- Risks: base/stride/size registers strongly imply order-sensitive programming; writing the wrong engine’s header would redirect traffic to another DMA core; no semantic guards exist in the header itself.
- Study notes: the register ordering suggests a setup flow of config -> src/dst geometry -> completion target -> security/QoS -> `COMMIT` -> inspect `STS*`/error/debug.
