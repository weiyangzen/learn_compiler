# Research: sources/bpf-next/drivers/mmc/host/sdricoh_cs.c

Source group: `group-002326-0d0d3f69ac2e`
Grouped report: `Docs/researches/groups/group-002326-0d0d3f69ac2e_research.md`

## `sources/bpf-next/drivers/mmc/host/sdricoh_cs.c`
- Purpose: standalone MMC host driver for Ricoh SD readers behind RL5c476 CardBus/PCMCIA bridges. It does not use SDHCI; it directly drives a vendor register set via PCI BARs discovered from a PCMCIA device.
- Important symbols: `struct sdricoh_host` holds MMIO base, PCI device, and `app_cmd` state. Core flows are `sdricoh_reset()`, `sdricoh_mmc_cmd()`, `sdricoh_blockio()`, `sdricoh_request()`, and `sdricoh_set_ios()`. Module parameter `switchlocked` flips read-only interpretation.
- Configuration: fixed resource assumptions (`SDRICOH_PCI_REGION_SIZE`, version check against `R104_VERSION == 0x4000`), hard-coded timeouts, and supported PCMCIA IDs. Power/bus-width settings are magic register values in `sdricoh_set_ios()`.
- Dependencies: PCMCIA core for device matching/lifecycle, PCI for BAR mapping, MMC core, MMIO polling helpers, and highmem mapping for data buffers.
- Integration role: bespoke host implementation for legacy hardware. It implements only minimal MMC host ops (`request`, `set_ios`, `get_ro`) and performs synchronous PIO transfers block-by-block.
- Risks: data path only uses `data->sg` directly inside a block loop and assumes a simple layout; it is much less general than modern scatter-gather aware hosts. Register semantics are mostly magic values. Error handling is basic, there is no IRQ-driven async engine, and frequency/voltage management is effectively stubbed.
- Study notes: this is a good contrast with SDHCI: custom command encoding, custom status polling, no DMA, no tuning, and a much narrower MMC feature surface.
