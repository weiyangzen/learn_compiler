# Research: sources/bpf-next/drivers/remoteproc/mtk_scp_ipi.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/mtk_scp_ipi.c`
- Purpose: MediaTek SCP IPI transport layer and SRAM-aligned write helper, exported for SCP clients and used internally by `mtk_scp.c`.
- Important symbols/config: `scp_ipi_register/unregister`, per-ID mutex helpers `scp_ipi_lock/unlock`, `scp_memcpy_aligned()` for word-only SRAM writes, and `scp_ipi_send()` which serializes sends with `send_lock`, polls host-to-SCP doorbell clear, writes payload/metadata, triggers interrupt, and optionally waits for ACK.
- Dependencies/integration: requires initialized `struct mtk_scp` fields from `mtk_scp.c` (`clk`, `cluster->reg_base`, `send_buf`, `ack_wq`, `ipi_id_ack[]`, SoC register offsets from `mtk_common.h`).
- Risks/study notes: `scp_ipi_send()` rejects reserved IDs (`<= SCP_IPI_INIT`, `SCP_IPI_NS_SERVICE`) and assumes caller-provided buffer length fits SoC-specific shared buffer; timeout is hardcoded 2 seconds for register polling and separate ACK wait uses caller-supplied milliseconds; clock is enabled around every send.
