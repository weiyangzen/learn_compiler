# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/common.h

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/common.h`
Purpose: central shared header for stmmac core types, version constants, DMA feature flags, queue/stat structures, and common helper prototypes. Important symbols: core version IDs (`DWMAC_CORE_*`, `DWXGMAC_*`), statistics structs (`stmmac_extra_stats`, per-queue stats), `struct dma_features`, and `struct mac_device_info` that binds MAC/DMA/descriptor/PTP/MMC ops tables. Dependencies/integration: nearly every stmmac source will depend on these definitions; it is the subsystem’s main ABI between the generic core and hardware-specific backends. Risks/study notes: many bit definitions and capability fields are hardware-contract sensitive; queue-size macros assume power-of-two descriptor counts, and `STMMAC_NEXT_ENTRY` depends on that invariant.
