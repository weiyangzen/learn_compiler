# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/debug.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/debug.h`
- Purpose: Debugfs declarations and no-op stubs for WCN36XX.
- Important symbols: `WCN36xx_MAX_DUMP_ARGS`, `struct wcn36xx_dfs_file`, `struct wcn36xx_dfs_entry`, `wcn36xx_debugfs_init()/exit()`.
- Dependencies/config: Conditional on `CONFIG_WCN36XX_DEBUGFS`.
- Integration role: Lets the main driver embed debugfs state without scattering `#ifdef`s.
- Risks: Header exposes debugfs object layout; consumers must keep it synchronized with `debug.c`.
- Study notes: Stubbed inline implementations make call sites unconditional when debugfs is disabled.
