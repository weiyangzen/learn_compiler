# Research: sources/bpf-next/sound/soc/apple/mca.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/apple/mca.c`
Purpose: full Apple MCA ASoC driver modeling each MCA cluster as a frontend PCM DAI and each I2S port as a backend DAI, with DPCM routing between them. Important symbols are `struct mca_cluster`, `struct mca_data`, FE/BE ops, `mca_configure_serdes()`, DMAengine PCM helpers, and `apple_mca_probe()` which derives cluster count from MMIO span and dynamically allocates `2 * nclusters` DAIs; dependencies include OF DMA, clocks, reset, PM domains, regmap-style raw MMIO, and ASoC DPCM. Risks/study notes: there are several hardware-magic bits (`SERDES_CONF_UNK*`, TODO on DMA adapter semantics), compile-time `USE_RXB_FOR_CAPTURE` changes behavior materially, backend routing assumes one FE per BE, and concurrency/power/clock sequencing is sophisticated enough that this file deserves control-flow tracing before modification.
