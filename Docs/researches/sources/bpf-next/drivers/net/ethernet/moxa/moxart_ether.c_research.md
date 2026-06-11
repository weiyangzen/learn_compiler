# Research: sources/bpf-next/drivers/net/ethernet/moxa/moxart_ether.c

Source group: `group-002598-6d4dbd93ebce`
Grouped report: `Docs/researches/groups/group-002598-6d4dbd93ebce_research.md`

## `sources/bpf-next/drivers/net/ethernet/moxa/moxart_ether.c`
- Purpose: platform Ethernet MAC driver for MOXA ART hardware using descriptor rings, coherent DMA descriptors, interrupt-driven TX completion, and NAPI RX polling.
- Important symbols/configuration: `moxart_mac_open`/`moxart_mac_stop` manage reset/ring setup/enable; `moxart_mac_setup_desc_ring` initializes TX/RX descriptors and RX DMA mappings; `moxart_mac_start_xmit` maps SKB payloads into TX descriptors and kicks `REG_TX_POLL_DEMAND`; `moxart_rx_poll` drains RX descriptors into fresh SKBs; `moxart_mac_interrupt` handles TX done and schedules RX NAPI; `moxart_mac_probe` allocates coherent rings, buffers, IRQ, and registers the netdev.
- Dependencies: depends on platform/OF resource discovery, DMA API, NAPI, and the register/descriptor definitions in `moxart_ether.h`.
- Integration role: complete standalone SoC MAC driver with a simple platform-driver shape and `of_match_table` entry `"moxa,moxart-mac"`.
- Risks: buffer/descriptor ownership is manual and relatively old-style. RX buffers are preallocated and copied into newly allocated SKBs rather than zero-copy. TX completion logic frees all descriptors from `tx_tail` to `tx_head` on `XPKT_OK_INT_STS`, so it assumes hardware completion ordering and no gaps. Multicast hash programming only ORs bits into hardware and visible code does not clear tables before recomputing.
- Study notes: best read alongside the header; descriptor field semantics are defined there. The datapath is simpler than MANA: fixed ring sizes, fixed buffers, no page-pool/XDP, no phylink.
