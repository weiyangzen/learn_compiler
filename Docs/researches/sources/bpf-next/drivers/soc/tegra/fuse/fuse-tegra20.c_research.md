# Research: sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra20.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra20.c`
Purpose: Tegra20-specific fuse backend, notable for using APBDMA for runtime reads.

Important symbols/configuration:
- `tegra20_fuse_read_early()` performs direct MMIO reads from `FUSE_BEGIN + offset`.
- `tegra20_fuse_read()` uses a DMA slave transfer into a coherent `u32` buffer, serialized by `fuse->apbdma.lock` and gated by runtime PM.
- `tegra20_fuse_probe()` allocates the DMA channel/buffer and installs cleanup actions.
- `tegra20_fuse_init()` sets `read_early`, initializes revision/speedo data, and seeds randomness from SKU/UID fuses.
- `tegra20_fuse_soc` binds init/probe/info and selects `tegra_soc_attr_group`.

Dependencies:
- DMAEngine APIs, runtime PM, Tegra APBDMA compatibility match, speedo init from `tegra20_init_speedo_data()`.

Integration role:
- Supplies the Tegra20 implementation behind the generic core driver.
- Adds boot randomness using fuse-derived identity/process fields.

Risks:
- `tegra20_fuse_read()` returns a `u32`, so PM/DMA configuration errors collapse into a numeric return value indistinguishable from a legitimate fuse value.
- DMA timeout only warns and terminates the channel; callers still get `0`.
- Probe intentionally returns `-EPROBE_DEFER` if APBDMA is unavailable.

Study notes:
- Tegra20 is the outlier; later chips use direct MMIO runtime reads instead of DMA.
- The coherent buffer lifecycle is entirely devm-action managed.
