# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/wed.c

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/wed.c`
- Purpose: integration layer between mt76 and MediaTek WED offload for RX buffer population, ring setup/reset, token budgeting, and TC setup.
- Important symbols/integration: `mt76_wed_init_rx_buf`, `mt76_wed_release_rx_buf`, `mt76_wed_dma_setup`, `mt76_wed_offload_enable/disable`, `mt76_wed_net_setup_tc`, `mt76_wed_dma_reset`; depends on `mtk_wed_device_*`, RX token helpers, DMA queue reset/fill helpers, and completion objects in `dev->mmio`. Risks/study notes: queue flags are temporarily rewritten during setup, several ring types have custom reset/fill behavior, and WED token resizing directly affects TX blocking thresholds.
