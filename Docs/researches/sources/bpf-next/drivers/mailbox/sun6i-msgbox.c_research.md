# Research: sources/bpf-next/drivers/mailbox/sun6i-msgbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/sun6i-msgbox.c`
- Purpose: Allwinner sun6i/sun8i/sun9i/sun50i message-box controller with 8 fixed channels, remote/local IRQ status snooping, and firmware-defined channel direction.
- Important symbols/config: direction bits live in `CTRL_REG(n)` (`CTRL_RX`, `CTRL_TX`); RX/TX IRQ bits interleave in local/remote IRQ registers; controller stores only a backpointer in `con_priv` and derives channel number from channel array position.
- Core flow: send writes one 32-bit word to the per-channel message register and depends on the remote side to clear its RX IRQ when the FIFO is emptied; `last_tx_done()` polls remote RX IRQ status to decide whether the peer has actually consumed the message; local IRQ handler drains RX FIFOs for enabled channels and forwards each 32-bit word via `mbox_chan_received_data()`.
- Dependencies/integration: probe enables the clock, deasserts reset once, maps MMIO, disables all local IRQs, requests the one IRQ, and registers a poll-based controller with `peek_data`; startup only enables RX IRQs on channels already configured as RX by firmware.
- Risks/study notes: the driver explicitly does not program channel direction and does not reassert reset on failure/remove because firmware or secure world may share the block; TX uses a warning rather than hard failure if a channel is misconfigured directionally.
