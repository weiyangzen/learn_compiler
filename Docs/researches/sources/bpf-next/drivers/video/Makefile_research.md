# Research: sources/bpf-next/drivers/video/Makefile

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/Makefile`
- Build manifest for the `drivers/video` subtree, mapping Kconfig symbols to common helper objects and subdirectories.
- Notable mappings: `CONFIG_APERTURE_HELPERS -> aperture.o`, `CONFIG_VIDEO -> cmdline.o nomodeset.o`, `CONFIG_VIDEOMODE_HELPERS -> display_timing.o videomode.o` plus OF-specific helpers, and unconditional descent into `backlight/` and `fbdev/`.
- Integration/study notes: useful for identifying which infrastructure is always built versus conditionally selected; `screen_info` is split between generic and PCI pieces, and console/logo inclusion is controlled by `VT`/`LOGO` symbols.
