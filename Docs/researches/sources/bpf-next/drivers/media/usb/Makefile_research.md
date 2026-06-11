# Research: sources/bpf-next/drivers/media/usb/Makefile

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/usb/Makefile`
- Purpose: build-system entrypoint for USB media driver subdirectories.
- Important symbols/configuration: unconditional `obj-y` for DVB USB-only core directories; conditional `obj-$(CONFIG_...)` per driver family, including `airspy/`, `em28xx/`, `au0828/`, etc.
- Dependencies: Kconfig-generated `CONFIG_*` symbols.
- Integration role: maps Kconfig selections to actual directory compilation.
- Risks: some DVB USB directories are always descended into here, so selection logic likely happens deeper in those subtrees.
- Study notes: check this after Kconfig when verifying whether a driver should be built.
