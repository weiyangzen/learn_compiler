# Research: sources/bpf-next/drivers/dma/tegra20-apb-dma.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/tegra20-apb-dma.c`
Implements the NVIDIA Tegra APB DMAEngine driver for Tegra20/30/114/148, including probe/remove, runtime/system PM, OF DMA translation, descriptor preparation, interrupt handling, and residue reporting. Core symbols are `struct tegra_dma`, `struct tegra_dma_channel`, `struct tegra_dma_desc`, `struct tegra_dma_sg_req`, plus chip-specific `tegra_dma_chip_data`; hardware differences are captured by `support_channel_pause`, `support_separate_wcount_reg`, register stride, and channel count. It depends on Linux DMAEngine core, runtime PM, reset/clk APIs, OF DMA registration, and tracepoints from `trace/events/tegra_apb_dma.h`. Integration role: exposes slave and cyclic DMA channels to APB peripherals, translating `dma_slave_config` and SG/cyclic requests into per-channel register programming and callback/tasklet completion flow. Risks/study points: heavy lock/list statefulness, pause/resume races around `ISE_EOC`, cyclic residue logic is subtle and handles counter wrap heuristically, and `tdc_configure_next_head_desc()` uses list primitives in a way worth re-checking when reasoning about next-request selection.
