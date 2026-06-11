# Research: sources/bpf-next/sound/soc/tegra/tegra210_admaif.h

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_admaif.h`
- Purpose: Register/bitfield header for ADMAIF plus the private driver state shared by all supported Tegra generations.
- Important symbols/config: Per-SoC layout constants (`*_LAST_REG`, `*_CHANNEL_COUNT`, `*_TX_BASE`, `*_RX_BASE`, `*_GLOBAL_BASE`, `*_MAX_CHANNEL`), RX/TX/global register offsets, pack/enable/reset bits, and large tables of FIFO/CIF reset defaults used to seed regcache.
- Dependencies/integration: Defines `struct tegra_admaif_soc_data` and `struct tegra_admaif`, which let `tegra210_admaif.c` switch register maps/components/DAI counts by DT compatible instead of by `if` ladders.
- ABI/binary relevance: The base/stride/default constants are the hardware contract for register programming and DMA FIFO placement; the per-generation defaults are especially relevant for bring-up and regcache sync behavior.
- Study notes: `DATA_*BIT` and `ADMAIF_*_PATH` enums are small but central: the `.c` file uses them to choose pack mode and pick the mono/stereo conversion arrays.
