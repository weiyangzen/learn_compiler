# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mmio.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_mmio.c`
Purpose: MMIO backend for beacon/pre-TBTT handling, DMA/NAPI setup, IRQ dispatch, MAC start, and watchdog reset infrastructure. Important symbols: `mt76x02_dma_init`, `mt76x02_irq_handler`, `mt76x02_watchdog_reset`, `mt76x02_mac_start`, `mt76x02_wdt_work`, `mt76x02e_init_beacon_config`. Dependencies/integration: binds shared MAC/DFS code to PCIe-like hardware queues, tasklets, NAPI, worker threads, and MCU restart hooks. Risks/study notes: watchdog reset path is invasive and must preserve/rebuild WCID/key state, IRQ masking/unmasking is fine-grained, and restart vs non-restart paths diverge based on MCU restart support.
