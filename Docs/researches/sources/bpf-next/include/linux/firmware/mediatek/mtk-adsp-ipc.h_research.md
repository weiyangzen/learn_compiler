# Research: sources/bpf-next/include/linux/firmware/mediatek/mtk-adsp-ipc.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/mediatek/mtk-adsp-ipc.h`
- Purpose: MediaTek ADSP mailbox IPC abstraction.
- Important symbols: request/response channel indices/opcodes, `struct mtk_adsp_ipc_ops`, per-channel `struct mtk_adsp_chan`, top-level `struct mtk_adsp_ipc`, private-data accessors, and `mtk_adsp_ipc_send()`.
- Dependencies/integration: mailbox client/controller interfaces and device model; likely used by ADSP remoteproc/audio drivers.
- Risks/study notes: unlike i.MX, there are no config stubs here, so linkage depends on always-available implementation. Operation model is deliberately tiny: send an opcode on a selected mailbox channel and dispatch callbacks elsewhere.
