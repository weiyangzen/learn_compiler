# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_debugfs.h

Source group: `group-002461-5c1f2d9e0b5a`
Grouped report: `Docs/researches/groups/group-002461-5c1f2d9e0b5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hibmcge/hbg_debugfs.h`
- Purpose: debugfs API surface for `hibmcge`.
- Important symbols/config: exports module-level register/unregister and per-device `hbg_debugfs_init()`.
- Dependencies/integration: included by `hbg_main.c`; no standalone state.
- Risks/study notes: simple declaration header, mainly signals that debugfs setup is optional and centralized.
