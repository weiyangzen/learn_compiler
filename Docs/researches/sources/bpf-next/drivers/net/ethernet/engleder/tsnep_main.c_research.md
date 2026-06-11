# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep_main.c

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep_main.c`
- Purpose: core TSNEP netdev driver for Engleder TSN endpoint MAC. It owns probe/remove, PHY/MDIO hookup, queue/IRQ/NAPI lifecycle, TX/RX ring management, stats, multicast filtering, MAC address programming, XDP/XSK entry points, and net_device ops.
- Important symbols/config: RX buffer geometry (`TSNEP_RX_OFFSET`, `TSNEP_HEADROOM`, `TSNEP_MAX_RX_BUF_SIZE`, `TSNEP_XSK_RX_BUF_SIZE`), DMA address split helpers, IRQ coalescing (`TSNEP_COALESCE_USECS_*`), TX entry type bitfield (`TSNEP_TX_TYPE_*`), and XDP status bits (`TSNEP_XDP_TX`, `TSNEP_XDP_REDIRECT`).
- Dependencies: heavily coupled to `tsnep.h`/`tsnep_hw.h` register layouts and struct definitions; uses PHYLIB, MDIO, page_pool, NAPI, XDP core, AF_XDP (`xsk_*`), PTP hooks, TAPRIO/TC hooks, and RXNFC helpers provided by sibling TSNEP files.
- Integration role: `tsnep_probe()` builds `net_device`, discovers queue count from `ECM_TYPE`, initializes MAC/MDIO/PHY/PTP/TC/RXNFC, advertises features (`NETIF_F_SG`, loopback, XDP feature flags), and registers the netdev. `tsnep_netdev_open()`/`close()` orchestrate queue/ring open/close, PHY start/stop, IRQ masking, and NAPI enablement.
- TX path study notes: descriptors are allocated in coherent pages, linked as a ring, and activated by writing owner/user flags last after `dma_wmb()`. Normal SKB TX, XDP_TX/NDO_XMIT, and AF_XDP zero-copy all reuse the same ring with separate type tags and cleanup paths. Queue stop/wake thresholds intentionally reserve `MAX_SKB_FRAGS + 1` slots for the slow path.
- RX path study notes: page-pool mode and XSK zero-copy mode are both supported. Refill logic can reuse the just-consumed buffer to avoid ring starvation. RX timestamps are delivered via inline metadata stored before packet data. XDP_PASS falls through to SKB build; XDP_TX and XDP_REDIRECT are flushed after polling.
- Risks: descriptor ownership/user-flag logic is subtle and hardware-specific; wrong ordering breaks completion detection. RX/XSK reopen/disable paths rely on careful state transitions while NAPI/IRQs are quiesced. Several loops poll hardware state with long timeouts; failures degrade availability rather than being silently ignored. `tsnep_mac_set_address()` casts raw MAC bytes to `u32/u16`, so alignment/endian assumptions are embedded in register programming.
