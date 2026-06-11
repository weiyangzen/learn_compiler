# Research: sources/bpf-next/drivers/video/fbdev/core/Kconfig

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/Kconfig`
Purpose: Kconfig surface for fbdev core, helper libraries, legacy `/dev/fb*`, endianness handling, deferred I/O, memory-model-specific helpers, DDC, backlight, mode helpers, and console tileblitting. Important symbols/config: `FB_CORE`, `FB_DEVICE`, `FB_CFB_*`, `FB_SYS_*`, `FB_IOMEM_*`, `FB_DEFERRED_IO`, `FB_DMAMEM_HELPERS`, `FB_FOREIGN_ENDIAN` choice, `FB_BACKLIGHT`, `FB_MODE_HELPERS`, `FB_TILEBLITTING`. Dependencies/integration: expresses how helper objects in `core/Makefile` get selected and whether drivers can rely on generic draw/file-op codepaths. Risks: several symbols are thin glue with non-obvious side effects through `select`; endianness and reverse-pixel helpers alter low-level raster behavior globally. Study notes: map driver expectations to these symbols before assuming helper availability.
