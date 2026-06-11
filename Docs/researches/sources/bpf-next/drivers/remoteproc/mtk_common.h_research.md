# Research: sources/bpf-next/drivers/remoteproc/mtk_common.h

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/mtk_common.h`
- Purpose: common register definitions and shared structures for MediaTek SCP remoteproc support.
- Important symbols/config: SoC register offsets and bit masks for MT8183/8186/8188/8192/8195; runtime structures `scp_run`, `scp_ipi_desc`, `mtk_scp_sizes_data`, `mtk_scp_of_data`, `mtk_scp_of_cluster`, `mtk_scp`, and shared IPI buffer layout `struct mtk_share_obj`.
- Dependencies/integration: included by `mtk_scp.c` and `mtk_scp_ipi.c`; `mtk_scp_of_data` is the per-SoC vtable for clock/reset/load/IRQ/address translation behavior.
- Risks/study notes: `mtk_scp` exposes many cross-file invariants: `share_buf`, `recv_buf/send_buf`, `ipi_desc[]`, cluster list/refcount, and rpmsg subdev ownership; changing sizes or register macros affects multiple SoC paths.
