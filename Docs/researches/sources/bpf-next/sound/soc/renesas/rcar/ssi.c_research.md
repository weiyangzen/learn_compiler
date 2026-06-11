# Research: sources/bpf-next/sound/soc/renesas/rcar/ssi.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/ssi.c`
- Purpose: SSI endpoint implementation covering DMA and PIO modes, master-clock generation through ADG, pin-sharing, multi-SSI/TDM behavior, interrupt/XRUN handling, and fallback from DMA to PIO.
- Important symbols/config: `struct rsnd_ssi` caches `SSICR`/`SSIWSR` fields and PIO pointer state; `rsnd_ssi_clk_query()` finds usable master-clock multiples; `rsnd_ssi_master_clk_start()` programs ADG-backed clocking for provider mode; `rsnd_ssi_config_init()` translates DAI format/TDM/width into register bits; `rsnd_ssi_dma_ops` vs `rsnd_ssi_pio_ops` split transfer model.
- Dependencies/integration/risks: tightly coupled to ADG, SSIU, DMA, and core channel/rate helpers; DT flags `shared-pin`, `no-busif`, `pio-transfer` materially change behavior. Risk surface is large: shared parent SSI state, multi-secondary synchronization, TDM split special width handling, and fallback paths mean lifecycle bugs can be topology-dependent.
