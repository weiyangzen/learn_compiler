# Research: sources/bpf-next/drivers/mailbox/qcom-cpucp-mbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/qcom-cpucp-mbox.c`
- Purpose: Qualcomm APSS<->CPUCP mailbox controller with 3 channels, separate TX/RX register banks, and per-channel enable bits in shared RX state.
- Important symbols/config: supported channels are fixed by `APSS_CPUCP_IPC_CHAN_SUPPORTED=3`; RX status, clear, enable, and map are 64-bit registers; per-channel payload is read/written from `*_MBOX_CMD(i) + 0x4`.
- Core flow: probe disables all RX channels, clears state, zeroes the map, requests one IRQ, then writes a full 64-bit receive-command mask; IRQ handler scans set bits in RX status, reads one 32-bit value per channel, calls `mbox_chan_received_data()` while holding the channel lock if a client is bound, and clears the handled bit.
- Dependencies/integration: startup/shutdown toggle the RX enable bit for a channel; no TX completion mode is advertised, so sends are asynchronous single-register writes.
- Risks/study notes: receive path intentionally serializes against `chan->cl` changes with the framework lock; payload width is only the one command word at offset `0x4`, despite 64-bit RX status bookkeeping.
