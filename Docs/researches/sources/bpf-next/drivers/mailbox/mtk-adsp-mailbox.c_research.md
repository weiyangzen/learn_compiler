# Research: sources/bpf-next/drivers/mailbox/mtk-adsp-mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mtk-adsp-mailbox.c`
- Purpose: MediaTek ADSP mailbox controller exposing one channel backed by simple set/clear registers and a threaded RX IRQ.
- Important symbols/config: `mtk_adsp_mbox_cfg` defines SoC-specific register offsets (`set_in`, `set_out`, `clr_in`, `clr_out`) for MT8186 and MT8195; `last_tx_done` returns true when `set_in` reads back as zero.
- Core flow: threaded IRQ top-half reads `set_out`, clears it via `clr_out`, then wakes the threaded handler; thread callback calls `mbox_chan_received_data(chan, NULL)`; `send_data` writes one 32-bit message to `set_in`; startup/shutdown clear both IN and OUT mailboxes.
- Dependencies/integration: DT translation ignores phandle args and always returns the only channel; controller uses framework polling for TX completion plus threaded IRQ for RX notifications.
- Risks/study notes: RX callbacks receive no payload, so clients must infer content from shared state elsewhere; only one channel is exposed regardless of phandle arguments.
