# Research: sources/bpf-next/drivers/remoteproc/mtk_scp.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/mtk_scp.c`
- Purpose: full MediaTek SCP remoteproc implementation, including firmware loading, boot handshake via IPI, SoC-specific SRAM/power/reset sequencing, optional multi-core cluster support, rpmsg subdevice integration, exported client APIs, and suspend handling.
- Important symbols/config: `scp_ops` overrides `load`, `parse_fw`, `start`, `stop`, `da_to_va`; `scp_ipi_init()` locates `.ipi_buffer` or falls back to per-SoC offset; many `mt8183/86/88/92/95_*` helpers encode reset, IRQ, SRAM/L2TCM power, and offset programming; cluster management uses `struct mtk_scp_of_cluster` list plus `l2tcm_refcnt`.
- Dependencies/integration: depends on `mtk_common.h`, `mtk_scp_ipi.c` exported functions, remoteproc ELF helpers, rpmsg helper `mtk_rpmsg_create_rproc_subdev`, reserved DMA memory, child `mediatek,scp-core` platform devices for dual-core variants, and DT-compatible-selected `mtk_scp_of_data`.
- Risks/study notes: boot success depends on `SCP_IPI_INIT` callback waking `run.wq` within 2s; clock handling is unusual because some SoCs use `clk == NULL` and rely on no-op clock paths; dual-core flows use last-created core as cluster drvdata on parent remove; L2TCM refcounting is shared state and must stay balanced across core0/core1 start-stop paths.
