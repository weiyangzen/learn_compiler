# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_debugfs.h

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_debugfs.h`
- Purpose: debugfs interface declaration with a no-op stub path when `CONFIG_RSI_DEBUGFS` is disabled.
- Important symbols/config: `rsi_init_dbgfs()`, `rsi_remove_dbgfs()`, `struct rsi_dbg_files`, `struct rsi_debugfs`, `MAX_DEBUGFS_ENTRIES`.
- Integration role: lets attach/detach code optionally register per-device debugfs state without scattering `#ifdef`s.
- Dependencies: `rsi_main.h` for core types and Linux `debugfs.h`.
- Risks: none in this header beyond ABI expectations for the hidden implementation.
- Study notes: only the stubs and struct shells are visible here; behavior lives elsewhere.
