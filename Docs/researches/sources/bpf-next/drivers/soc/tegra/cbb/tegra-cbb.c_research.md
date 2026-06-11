# Research: sources/bpf-next/drivers/soc/tegra/cbb/tegra-cbb.c

Source group: `group-003294-d20f7a4b1493`
Grouped report: `Docs/researches/groups/group-003294-d20f7a4b1493_research.md`

## `sources/bpf-next/drivers/soc/tegra/cbb/tegra-cbb.c`
- Purpose/integration: Common support layer for Tegra CBB drivers; provides formatted printing helpers, debugfs hookup, generic ops dispatch (`stall_enable`, `fault_enable`, `error_clear`, `get_status`), IRQ discovery, and `tegra_cbb_register()`.
- Key details/risks: The abstraction depends on `struct tegra_cbb`/`tegra_cbb_ops` from `<soc/tegra/tegra-cbb.h>`; `tegra_cbb_get_irq()` interprets one IRQ as secure-only and two IRQs as non-secure + secure. Risk is that debugfs is a single static file instance bound to the first registered CBB object, so behavior relies on SoC-specific `debugfs_show()` implementations iterating global state instead of using only `file->private`.
