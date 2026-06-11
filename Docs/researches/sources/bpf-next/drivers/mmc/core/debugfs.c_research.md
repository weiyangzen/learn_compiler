# Research: sources/bpf-next/drivers/mmc/core/debugfs.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/debugfs.c`
- Purpose: debugfs support for MMC hosts and cards, including optional fault injection and writable runtime tuning knobs.
- Important symbols: `mmc_add_host_debugfs()`, `mmc_add_card_debugfs()`, `mmc_ios_show()`, writable `clock`, `caps`, `caps2`, `err_stats`, and optional `fail_mmc_request`.
- Dependencies/config: depends on `CONFIG_DEBUG_FS`; fault injection pieces additionally depend on `CONFIG_FAIL_MMC_REQUEST`.
- Integration role: exposes host/card state for debugging and basic fault injection without changing production fast paths.
- Risks/study notes: writable debugfs nodes can materially alter runtime behavior (`clock`, capability bits, error stats), so this is diagnostic code with real side effects. Good anchors are `mmc_ios_show()` and `mmc_add_host_debugfs()`.
