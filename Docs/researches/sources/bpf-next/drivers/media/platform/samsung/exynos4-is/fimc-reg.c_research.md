# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-reg.c

Source group: `group-002211-69d26baa03f6`
Grouped report: `Docs/researches/groups/group-002211-69d26baa03f6_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-reg.c`
- Purpose: low-level register programming helpers for the classic FIMC block used by capture and m2m paths.
- Important symbols: reset, rotation/flip helpers, scaler setup (`fimc_hw_set_prescaler()/set_mainscaler()`), DMA path setup (`fimc_hw_set_in_dma()/set_out_dma()`), camera input configuration, capture activation/deactivation, writeback SYSREG programming.
- Dependencies/config: uses `fimc-reg.h` register definitions, `fimc-core.h` context/frame/scaler structures, and optional `regmap` access to system registers for ISP writeback.
- Integration role: central hardware abstraction for FIMC datapath programming; higher-level code computes formats/scaling/crops and this file turns them into register writes.
- Risks: many helpers assume caller-prepared frame fields and DMA offsets are already valid; writeback configuration uses external SYSREG state and SoC-specific assumptions (`fimc->id < 3`).
- Study notes: rotation chooses input or output rotator based on sink/output path; tiled format handling lives in DMA parameter programming, not in generic format negotiation.
