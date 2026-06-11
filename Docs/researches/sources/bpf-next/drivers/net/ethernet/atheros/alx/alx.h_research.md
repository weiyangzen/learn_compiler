# Research: sources/bpf-next/drivers/net/ethernet/atheros/alx/alx.h

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/alx.h`
- Purpose: ALX driver-private type definitions shared across the submodule.
- Important symbols: `struct alx_buffer`, `struct alx_rx_queue`, `struct alx_tx_queue`, `struct alx_napi`, `struct alx_priv`, and quirk flag `ALX_DEV_QUIRK_MSI_INTX_DISABLE_BUG`.
- Dependencies: generic DMA/netdevice/spinlock headers and the hardware ABI in `hw.h`.
- Integration role: main.c uses these structures to model queue state, coherent descriptor memory, interrupt topology, locking, and deferred work.
- Risks/study notes: the topology supports up to 8 NAPI contexts, but the visible main path only allocates one RX queue and multiple TX queues; locking is intentionally split across `irq_lock`, `stats_lock`, and `mtx`.
