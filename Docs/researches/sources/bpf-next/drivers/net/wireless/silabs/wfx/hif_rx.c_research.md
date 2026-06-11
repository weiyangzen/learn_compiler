# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_rx.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_rx.c`
- Purpose: dispatches incoming firmware HIF messages to the right host-side handler.
- Important symbols: `wfx_hif_generic_confirm()`, TX confirm handlers, startup/wakeup/event/scan/PM/generic/error/exception handlers, `hif_handlers[]`, and top-level `wfx_handle_rx()`.
- Integration/risk/study notes: this is the RX demux for BH-delivered skbs. Risks include confirm/indication misclassification, reliance on `hif_cmd.lock` to match pending commands, and chip-freeze behavior on async errors/exceptions. Study with `bh.c`, `data_rx.c`, and `hif_tx.c`.
