# Research: sources/bpf-next/arch/sh/drivers/platform_early.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/drivers/platform_early.c`
Purpose: early-platform framework for SH, allowing selected platform devices/drivers to match and probe before the full driver core is ready. Key symbols: early driver/device lists, `sh_early_platform_driver_register()`, `sh_early_platform_add_devices()`, `sh_early_platform_driver_register_all()`, `sh_early_platform_driver_probe()`, `early_platform_cleanup()`. Dependencies/integration: reimplements simplified platform matching and PM early init around `struct sh_early_platform_driver`. Risks/study notes: matching/probing order is list-based and command-line-influenced; uses `devres_head` temporarily as a private list link, so cleanup is mandatory.
