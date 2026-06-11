# Research: sources/bpf-next/drivers/firmware/mtk-adsp-ipc.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/mtk-adsp-ipc.c`
Purpose: generic mailbox IPC transport for MediaTek ADSP. Important symbols are exported `mtk_adsp_ipc_send()`, RX callback `mtk_adsp_ipc_recv()`, static channel-name table, and probe/remove logic. Dependencies: mailbox framework and externally defined `struct mtk_adsp_ipc`/ops from the MediaTek firmware header. Integration role: reusable transport layer for higher-level ADSP services. Risks/study notes: the driver assumes exactly two channels (`rx`, `tx`) and dispatches callbacks purely by fixed index.
