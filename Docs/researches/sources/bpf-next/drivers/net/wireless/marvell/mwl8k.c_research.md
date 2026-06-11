# Research: sources/bpf-next/drivers/net/wireless/marvell/mwl8k.c

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwl8k.c`
- Purpose: full Marvell TOPDOG PCI/mac80211 driver covering firmware loading, command transport, TX/RX rings, AP/STA mode switching, AMPDU state, encryption commands, scan/join flow, interrupt handling, and PCI probe/remove.
- Important symbols/config: `struct mwl8k_priv`, `struct mwl8k_cmd_pkt`, `rxd_ops`, large command-ID set (`MWL8K_CMD_*`), queue/ring structs, firmware image tables (`mwl8k_info_tbl`), async firmware state machine, and exported mac80211 ops in `mwl8k_ops`.
- Dependencies/integration/risk/study: integrates PCI BARs, DMA, firmware blobs, mac80211, tasklets/workqueues, and many firmware-specific structs/ABIs. It is the sole glue between Linux wireless abstractions and Marvell firmware/hardware queues. Highest-risk areas are AP-vs-STA firmware divergence, recursive firmware lock plus TX drain requirements, async firmware reload/restart sequencing, BA stream state transitions, and raw descriptor/command packing; study `mwl8k_fw_lock/post_cmd`, `mwl8k_txq_xmit`, `mwl8k_ampdu_action`, and the probe/reload path first.
