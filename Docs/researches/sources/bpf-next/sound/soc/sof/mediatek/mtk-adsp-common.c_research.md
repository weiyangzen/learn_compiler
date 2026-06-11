# Research: sources/bpf-next/sound/soc/sof/mediatek/mtk-adsp-common.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/mtk-adsp-common.c`
- Purpose: shared MediaTek helpers for panic dump, mailbox IPC bridging, BAR mapping, and PCM pointer handling.
- Important symbols/configuration: `mtk_adsp_dump()` reads oops/panic/stack and prints via `sof_print_oops_and_stack()`; `mtk_adsp_send_msg()` writes to host mailbox then kicks `mtk_adsp_ipc_send()`; reply/request callbacks bridge MTK IPC interrupts into generic SOF reply/RX handling; `mtk_adsp_stream_pcm_hw_params()` forces continuous position updates.
- Dependencies/integration: consumed by both MT8186 and MT8195 `snd_sof_dsp_ops`; depends on external `mtk-adsp-ipc` APIs and generic SOF mailbox/reply helpers.
- Risks: request handling infers panic state from `debug_box.offset + 4`; stream pointer fallback returns 0 on several failure cases, which is safe but not very diagnostic.
- Study notes: this is the thin adaptation layer between MediaTek mailbox transport and SOF core IPC expectations.
