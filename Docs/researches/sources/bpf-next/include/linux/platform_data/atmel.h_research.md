# Research: sources/bpf-next/include/linux/platform_data/atmel.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/atmel.h`
Compatibility header for Atmel power-management code. It conditionally declares `at91_suspend_entering_slow_clock()` when `CONFIG_ATMEL_PM` is enabled, otherwise provides a stub returning `0`. This reduces ifdef spread in callers; the study point is that callers treat “feature absent” as success, so this API does not indicate unsupported status distinctly.
