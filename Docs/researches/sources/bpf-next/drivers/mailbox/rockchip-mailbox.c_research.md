# Research: sources/bpf-next/drivers/mailbox/rockchip-mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/rockchip-mailbox.c`
- Purpose: Rockchip mailbox controller for RK3368-class hardware, moving `rockchip_mbox_msg { cmd, rx_size }` objects between CPU and MCU across 4 channels.
- Important symbols/config: separate A2B and B2A command/data register pairs per channel; each runtime channel stores the last outstanding `rockchip_mbox_msg *`; buffer size is derived from the MMIO resource span divided across channels and directions.
- Core flow: send caches the caller’s message pointer, writes command and expected RX size to A2B registers, and relies on B2A IRQs for completion; IRQ top-half matches status bit to the specific channel IRQ and wakes the threaded handler; thread callback returns the original `msg` pointer through `mbox_chan_received_data()` and clears the per-channel outstanding pointer.
- Dependencies/integration: probe enables `pclk_mailbox`, requests one threaded IRQ per channel, and registers a 4-channel mailbox controller using TX-done IRQ mode.
- Risks/study notes: `rockchip_mbox_send_data()` uses `struct rockchip_mbox_chan *chans = mb->chans` and then always indexes `chans->idx`, which is the first channel’s index, so the code as shown appears to ignore the actual `chan` argument when selecting a channel; completion passes the original message pointer back rather than newly read RX data.
