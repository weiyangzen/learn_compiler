# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/bh.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bh.h`
- Purpose: declares the BH/HIF runtime state embedded in `struct wfx_dev` and exposes BH entry points.
- Important symbols: `struct wfx_hif` fields `ctrl_ready`, `ctrl_reg`, `tx_buffers_empty`, `rx_seqnum`, `tx_seqnum`, `tx_buffers_used`; plus register/request APIs `wfx_bh_register()` and friends.
- Integration/risk/study notes: this header reveals the synchronization model: completions for control-register readiness and HIF command readiness, waitqueue for TX buffer draining, atomic cached control register. ABI risk is low; behavioral risk is in how other files honor these invariants.
