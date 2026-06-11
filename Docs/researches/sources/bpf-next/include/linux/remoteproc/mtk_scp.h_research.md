# Research: sources/bpf-next/include/linux/remoteproc/mtk_scp.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/remoteproc/mtk_scp.h`
Purpose: MediaTek SCP-specific remoteproc companion API for inter-processor interrupts and SCP handle management. Key items are `scp_ipi_handler_t`, `enum scp_ipi_id`, opaque `struct mtk_scp`, and helpers such as `scp_get()`, `scp_ipi_register()`, `scp_ipi_send()`, and hardware capability queries. Integration role is to let MediaTek client drivers talk to the SCP subsystem without depending on SCP internals, using remoteproc as the transport/lifecycle base. Risk: the IPI namespace is effectively ABI-like inside the platform, and `SCP_IPI_NS_SERVICE = 0xFF` / `SCP_IPI_MAX = 0x100` suggest sparse ID handling that callers must respect.
