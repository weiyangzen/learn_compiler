# Research: sources/bpf-next/drivers/net/ethernet/litex/litex_liteeth.c

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/litex/litex_liteeth.c`
- Purpose: simple platform netdriver for LiteX LiteEth soft-core Ethernet, using MMIO FIFO/slot buffers and a single IRQ handler.
- Important symbols/configuration:
  - Register layout split into MAC buffer control and PHY/MDIO area constants, though PHY/MDIO registers are not used in visible code.
  - Private state `struct liteeth` tracks MMIO bases, slot counts, slot size, current TX/RX slot.
  - Core entry points: `liteeth_probe()`, `liteeth_open()`, `liteeth_stop()`, `liteeth_start_xmit()`, `liteeth_interrupt()`, `liteeth_rx()`.
  - Device-tree properties: `litex,rx-slots`, `litex,tx-slots`, `litex,slot-size`.
- Dependencies:
  - LiteX MMIO helpers (`litex_read8/16/32`, `litex_write8/16`), platform resources, OF MAC address support, per-CPU software stats.
- Integration role:
  - Maps one “mac” region plus one shared “buffer” region, partitions buffer memory into RX then TX slots, and plugs into the Linux net stack with software stats.
- Risks:
  - No DMA API, no NAPI, and no phylib; throughput/interrupt mitigation is minimal.
  - RX length validation only checks `0 < len <= 2048`; actual slot size may differ, so correctness depends on hardware respecting configured slot boundaries.
  - TX queue wake/stop relies on reader event bits rather than queue depth tracking.
- Study notes:
  - This is a slot-buffered MMIO design, not descriptor DMA.
  - `dev_sw_netstats_*` plus `ndo_get_stats64` indicate a mostly software-accounted fast path.
