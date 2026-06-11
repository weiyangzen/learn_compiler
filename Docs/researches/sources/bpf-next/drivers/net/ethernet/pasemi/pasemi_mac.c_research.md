# Research: sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pasemi/pasemi_mac.c`
Purpose: main PA Semi MAC netdev driver implementing PCI probe/remove, MAC/DMA register programming, RX/TX rings, NAPI, PHY hookup, ethtool integration, MTU changes, and interrupt/timer handling.

Important symbols/configuration: `translation_enabled()` gates DMA translation bits; `mac_to_intf()` resolves MAC PCI `devfn` to DMA interface index; `pasemi_mac_open()/close()` own runtime bring-up/teardown; `pasemi_mac_start_tx()` maps skb fragments and emits TX descriptors; `pasemi_mac_clean_rx()/clean_tx()` reclaim DMA completions; checksum offload splits between inline flags for small packets and auxiliary checksum rings via `pasemi_mac_queue_csdesc()` for larger packets; `PE_MIN_MTU/PE_MAX_MTU`, `LOCAL_SKB_ALIGN`, and ring sizes from the header shape buffer behavior.

Dependencies: Linux netdev/NAPI/PHY/PCI/DMA APIs, OpenFirmware device tree properties (`local-mac-address`, `phy-handle`), and PA Semi-specific helpers/register macros from `asm/pasemi_dma.h` and `pasemi_mac.h`. It also relies on `pasemi_mac_ethtool_ops` defined elsewhere.

Integration role: this is the concrete NIC implementation bound to PCI IDs `0xa005`/`0xa006`, exposing `net_device_ops` and coordinating three hardware blocks: MAC, DMA controller, and I/O bridge. Open/setup allocates channels/rings and binds interrupts; remove/unregister unwinds device ownership.

Risks: teardown looks fragile because `pasemi_mac_remove()` unconditionally frees `mac->tx->chan` and `mac->rx->chan` after `unregister_netdev()`, while `ndo_stop` already frees TX/RX resources; that suggests a potential double-free/use-after-free path if close ran. TX error cleanup on map failure uses `dma_unmap_single()` in a loop for all mapped entries even though fragment mappings were created with `skb_frag_dma_map()`/page semantics. `pasemi_mac_replenish_rx_ring()` does not null-check `netdev_alloc_skb()` before `skb_reserve()`. Multicast, large MTU, and multiqueue are explicitly incomplete in the TODO.

Study notes: descriptor accounting is unusual: RX completions consume 4 qwords per packet (`8BRES` layout), TX bookkeeping stores `nr_frags` in `ring_info[fill].dma`, and ring “pending” counts in ethtool are divided by 2 or 4 because software indices track 8-byte entries, not packets. The MTU path partially hot-swaps RX buffers without full close/open.
