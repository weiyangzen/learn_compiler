# Research: sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra.c`
Purpose: core Tegra eFuse driver that bridges early boot fuse access, runtime platform-driver ownership, NVMEM exposure, and SoC identification.

Important symbols/configuration:
- Global singleton `static struct tegra_fuse *fuse` and exported `tegra_sku_info`.
- Match tables `tegra_fuse_match`, `tegra_fuse_acpi_match`, and legacy `car_match`.
- `tegra_fuse_probe()` hands early MMIO ownership to the real device, sets `fuse->soc`, registers the NVMEM provider, gets optional clock/reset, and performs a reset pulse.
- Early entrypoints `tegra_init_fuse()`, `tegra_fuse_read_early()`, `tegra_fuse_read_spare()`.
- Runtime/public API `tegra_fuse_readl()` and sysfs attribute groups `tegra_soc_attr_group` / `tegra194_soc_attr_group`.

Dependencies:
- SoC-specific descriptors from `fuse.h` (`struct tegra_fuse_soc`).
- Linux NVMEM, runtime PM, clocks, reset controller, OF/ACPI, SoC bus.
- APBMISC helpers such as `tegra_init_apbmisc()` and chip ID queries.

Integration role:
- Centralizes all fuse consumers behind NVMEM cells/lookups and exported read helpers.
- Populates `tegra_sku_info` during early boot so speedo/revision logic and regulator policy can use it later.
- Registers a SoC device with revision/platform strings for userspace.

Risks:
- Heavy reliance on a single global `fuse` object; not written for multiple instances.
- `tegra_fuse_read()` assumes 32-bit aligned reads (`bytes / 4`, stride 4).
- ACPI boot path only handles explicitly switched chip IDs in this file.
- Early-to-runtime remap handoff is delicate: probe restores/overrides `fuse->base` and finally `iounmap(base)`.

Study notes:
- Read this first when tracing any Tegra fuse access path.
- The main abstraction seam is `fuse->soc->init/probe/info/cells/lookups/keepouts`.
