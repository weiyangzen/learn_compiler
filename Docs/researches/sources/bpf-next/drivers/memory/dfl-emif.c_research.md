# Research: sources/bpf-next/drivers/memory/dfl-emif.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/dfl-emif.c`
- Purpose: Intel DFL EMIF feature driver exposing per-memory-interface init/calibration state and, on revision 0 only, a sysfs-triggered memory clear operation.
- Important symbols/config: `struct dfl_emif`, `struct emif_attr`, `emif_state_show()`, `emif_clear_store()`, dynamic sysfs visibility via `dfl_emif_visible()` using feature revision and capability bitmaps.
- Dependencies/integration: DFL bus driver (`module_dfl_driver`), 64-bit MMIO (`readq/writeq`), poll helper `readq_poll_timeout()`, sysfs `dev_groups`.
- Risks/study notes: clear is write-only and only accepts `"1"`; `EMIF_CTRL_CLEAR_EN` is treated carefully because its field is WO while other bits are RW; revision > 0 hides `_clear` attrs entirely; availability is derived from capability register bitmaps, so bad hardware reporting would directly affect sysfs layout.
