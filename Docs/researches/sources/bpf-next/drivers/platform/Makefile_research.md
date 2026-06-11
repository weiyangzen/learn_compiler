# Research: sources/bpf-next/drivers/platform/Makefile

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/Makefile`
Top-level platform-driver Makefile: maps config symbols to subdirectories (`CONFIG_CHROME_PLATFORMS` -> `chrome/`, `CONFIG_ARM64_PLATFORM_DEVICES` -> `arm64/`, etc.). Integration is purely Kbuild selection. Study note: nothing here forces compilation by itself; everything is gated by the listed config symbols.
