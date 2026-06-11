# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/interrupt.c

Source group: `group-002443-e141cd0e861e`
Grouped report: `Docs/researches/groups/group-002443-e141cd0e861e_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/interrupt.c`
- Purpose: interrupt and RX-polling support for the shared Tulip driver, with both NAPI and non-NAPI receive paths, RX refill, TX completion cleanup, and interrupt mitigation support.
- Important symbols/configuration: global tuning vars `tulip_rx_copybreak` and `tulip_max_interrupt_work`; `tulip_refill_rx()`, `tulip_poll()` or `tulip_rx()`, `phy_interrupt()`, and `tulip_interrupt()`; optional hardware mitigation table under `CONFIG_TULIP_NAPI_HW_MITIGATION`.
- Dependencies/integration: tightly bound to `struct tulip_private`, shared CSR/register definitions, DMA-mapped RX/TX rings, and Tulip core helpers like `tulip_restart_rxtx()` and `tulip_start_rxtx()`.
- Risks: interrupt logic is explicitly complex, especially around NAPI masking/ack ordering and old hardware quirks; RX ownership handling, refill timing, and error accounting are easy places for dropped packets or stalls; mitigation code changes IRQ latency/throughput tradeoffs.
- Study notes: this file is the operational core of the shared Tulip driver; compare NAPI vs non-NAPI branches to understand how the same ring format is serviced under two interrupt models.
