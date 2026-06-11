# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hisi_femac.c

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hisi_femac.c`
- Purpose: platform Fast Ethernet MAC driver with software circular TX/RX queues backed by simple hardware FIFOs.
- Important symbols: IRQ mask/control helpers; `hisi_femac_xmit_reclaim()` compares hardware TX-in-use count against driver state; `hisi_femac_rx_refill()` and `hisi_femac_rx()` manage RX SKBs; `hisi_femac_port_init()` programs MAC/global filtering and queue depths; probe/open/close suspend-resume paths integrate clocks, resets, and PHY.
- Dependencies/integration: uses platform MMIO, clock/reset control, OF PHY helpers, NAPI, and basic ethtool PHY ops; selected by `HISI_FEMAC`.
- Risks/study notes: queue management uses `CIRC_SPACE`/`CIRC_CNT` without descriptor metadata arrays beyond skb/DMA storage; RX and TX accounting mix netdev stats updates directly; MAC filtering supports a limited number of exact-match unicast/multicast slots and otherwise escalates to broader receive-to-CPU behavior.
