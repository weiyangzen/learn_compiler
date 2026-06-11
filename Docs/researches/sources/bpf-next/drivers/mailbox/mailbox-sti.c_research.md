# Research: sources/bpf-next/drivers/mailbox/mailbox-sti.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mailbox-sti.c`
- Purpose: STMicroelectronics STi mailbox controller driver implementing the Linux mailbox controller API for up to 4 hardware instances and a capped 20 logical channels.
- Important symbols/config: `sti_mbox_device` stores MMIO base, controller pointer, per-instance enabled bitmaps, and a spinlock; `sti_mbox_pdata` comes from OF match data (`st,stih407-mailbox` => 4 instances, 32 channels each); register offsets split IRQ status/set/clear and enable status/set/clear.
- Core flow: `sti_mbox_xlate()` allocates per-request `sti_channel` metadata into the first free framework slot; `startup` clears IRQ and enables the channel; `send_data` only pulses the IRQ-set register; RX IRQ top-half disables enabled channels and wakes the thread, thread callback emits `mbox_chan_received_data()`, clears IRQ, then re-enables the channel.
- Dependencies/integration: relies on the generic framework in `mailbox.c`, DT `mboxes` translation, and optional platform IRQ; without IRQ the probe registers a TX-only mailbox and uses framework polling via `last_tx_done`.
- Risks/study notes: `MBOX_BASE(mdev, inst)` advances by `inst * 4`, so instance windows are assumed to be tightly interleaved rather than large per-instance blocks; `STI_MBOX_CHAN_MAX` is a framework allocation cap, not hardware capacity; `shutdown` nulls `chan->con_priv`, so future xlate requests can reuse the slot.
