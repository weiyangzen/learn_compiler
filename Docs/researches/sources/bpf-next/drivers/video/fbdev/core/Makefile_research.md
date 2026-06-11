# Research: sources/bpf-next/drivers/video/fbdev/core/Makefile

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/Makefile`
Purpose: object composition for the fbdev core and helper libraries. Important symbols/config: `fb-y` aggregates core objects, `obj-$(CONFIG_...)` gates standalone helper objects, and console-specific pieces are conditionally folded into `fb.o` when `CONFIG_FRAMEBUFFER_CONSOLE=y`. Dependencies/integration: directly mirrors `Kconfig`; drivers using `FB_DEFAULT_IOMEM_OPS` or generic `cfb_*` depend on the helper objects built here. Risks: some functionality is linked into `fb.o` while other helpers are separate modules/objects, so missing config can surface as unresolved assumptions rather than obvious compile errors in drivers. Study notes: useful for tracing where APIs live and whether they are part of the monolithic core or optional helpers.
