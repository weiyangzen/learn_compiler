# Research: sources/bpf-next/drivers/mailbox/mtk-gpueb-mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mtk-gpueb-mailbox.c`
- Purpose: MediaTek GPUEB mailbox controller for MT8196-class SoCs, exposing multiple fixed-layout channels with asymmetric TX/RX data windows.
- Important symbols/config: channel descriptors (`mtk_gpueb_mbox_chan_desc`) define per-channel name, number, TX/RX offsets, and lengths; runtime channel state uses `atomic_t rx_status` with `GPUEB_MBOX_FULL` and `GPUEB_MBOX_BLOCKED`; maximum RX copy size is 32 bytes.
- Core flow: `send_data` rejects sends if `rx_status` is nonzero, writes 32-bit words directly to channel TX MMIO, and raises the channel IRQ bit; shared threaded IRQ path atomically marks a channel full, copies RX data from MMIO, clears IRQ, calls `mbox_chan_received_data()`, then releases the channel back to zero.
- Dependencies/integration: one shared IRQ and one shared clock are requested per active channel at startup/shutdown; controller uses TX polling against `GPUEB_MBOX_CTL_TX_STS`; DT match currently provides one 12-channel MT8196 variant.
- Risks/study notes: startup enables the clock per channel and requests the same shared IRQ multiple times with different `dev_id`; RX-side atomic state doubles as a send-side busy gate, so inbound traffic can transiently block TX.
