# Research: sources/bpf-next/sound/soc/tegra/tegra30_ahub.h

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra30_ahub.h`
- Purpose: exhaustive AHUB/APBIF register map, CIF bitfields, routing enums, exported API declarations, and the main SoC/driver state structs.
- Important symbols: `struct tegra30_ahub_cif_conf` is the generic CIF description consumed by both `tegra30_ahub_set_cif()` and `tegra124_ahub_set_cif()`; `enum tegra30_ahub_txcif`/`rxcif` define the routing namespace written into `AUDIO_RX` registers; `struct tegra30_ahub_soc_data` abstracts SoC-specific CIF packing and reset count.
- Dependencies/integration: included by the AHUB driver and by children that need FIFO/routing APIs or CIF definitions.
- Risks: visible enum naming inconsistencies such as `TEGRA30_AHUB_RXcIF_APBIF_RX2` and unusual DAM receiver entries make this header worth verifying against hardware docs before extending it; comments explicitly note that newer SoCs have more hardware capability than this ABI models.
- Study notes: this header is the reference point for understanding older Tegra audio topology because it defines both the routing space and the packed CIF control format.
