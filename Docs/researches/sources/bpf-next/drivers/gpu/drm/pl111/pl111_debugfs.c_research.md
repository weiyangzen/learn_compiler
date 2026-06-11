# Research: sources/bpf-next/drivers/gpu/drm/pl111/pl111_debugfs.c

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_debugfs.c`
- Purpose: exposes a debugfs register dump for PL111.
- Important symbols:
  - `pl111_reg_defs[]` lists a fixed set of timing/base/control/IRQ/current-address registers.
  - `pl111_debugfs_regs()` reads each register via `readl()` from `priv->regs`.
  - `pl111_debugfs_init()` registers a single `"regs"` debugfs entry.
- Dependencies/integration:
  - Uses `drm_debugfs` and `pl111_drm_dev_private`.
- Risks/study notes:
  - Pure read-only diagnostics; register coverage is selective, not exhaustive.
