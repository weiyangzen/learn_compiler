# Research: sources/bpf-next/drivers/block/aoe/aoenet.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/aoe/aoenet.c`
Purpose: Ethernet transport layer for AoE packet send/receive and interface filtering.

Important symbols/configuration: module param string `aoe_iflist`; transmit queue/thread state `skbtxq`, `txwq`, `kts`; `is_aoe_netif`, `set_aoe_iflist`, `aoenet_xmit`; RX handler `aoenet_rcv`; packet type registration `aoe_pt`.

Dependencies/integration: send path uses the generic AoE kthread helper from `aoecmd.c`; receive path demuxes AoE packets to `aoecmd_ata_rsp` and `aoecmd_cfg_rsp`; only processes packets from `init_net`.

Risks: filtering by interface name is string-based and global; TX queue is single-threaded; RX path drops packets that are not responses or have user-space tag-space bit set; namespace restriction means AoE is effectively init-net-only here.

Study notes: `aoenet_xmit` only enqueues and wakes the TX thread; actual transmission and `dev_put` happen in the kthread, not inline.
