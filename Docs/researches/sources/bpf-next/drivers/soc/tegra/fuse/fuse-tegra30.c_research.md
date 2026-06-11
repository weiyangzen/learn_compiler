# Research: sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra30.c

Source group: `group-003295-8a5bd68ff663`
Grouped report: `Docs/researches/groups/group-003295-8a5bd68ff663_research.md`

## `sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra30.c`
Purpose: shared fuse backend/data table file for Tegra30 and many later Tegra generations.

Important symbols/configuration:
- Common accessors `tegra30_fuse_read_early()` and `tegra30_fuse_read()` implement direct 32-bit MMIO reads with runtime PM.
- `tegra30_fuse_init()` installs those readers, initializes revision, optionally runs `speedo_init`, and adds randomness from wafer/vendor/lot coordinates.
- Per-SoC `tegra_fuse_soc` instances define `info`, NVMEM cells, cell lookups, keepouts, sysfs attribute group, and `clk_suspend_on`.
- Later SoCs introduce `nvmem_keepout` ranges to hide reserved/sensitive fuse regions from the generic NVMEM window.

Dependencies:
- `fuse-tegra.c` for registration and lookup installation.
- NVMEM cell/lookup/keepout infrastructure.
- Optional speedo init functions for 30/114/124/210.

Integration role:
- Acts as the SoC catalog for fuse layout differences while reusing one read path.
- Connects fuse cells to downstream devices such as thermal sensor, XUSB padctl, SATA, and GPU.

Risks:
- Large compile-time surface via many `CONFIG_ARCH_TEGRA_*` blocks; behavior depends on build config as much as runtime compatible strings.
- Cell offsets and keepout windows are hardcoded; layout mistakes would silently expose wrong fuse words.
- `tegra30_fuse_read()` returns `0` on PM failure.

Study notes:
- This file is mostly data definitions after the common read/init helpers.
- `clk_suspend_on` matters to the generic suspend logic in `fuse-tegra.c`.
