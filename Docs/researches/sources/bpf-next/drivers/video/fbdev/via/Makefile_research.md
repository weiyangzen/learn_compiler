# Research: sources/bpf-next/drivers/video/fbdev/via/Makefile

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/Makefile`
- Purpose: Build manifest for the VIA framebuffer module.
- Important symbols/configuration: `obj-$(CONFIG_FB_VIA) += viafb.o`; `viafb-y := ...` lists all objects linked into the final module.
- Dependencies: Kconfig symbol `CONFIG_FB_VIA` and the named source files.
- Integration role: Shows that the VIA driver is a multi-file monolith, with acceleration, outputs, EDID, clocks, GPIO, and modesetting split across many compilation units.
- Risks: Research on this subset is necessarily partial because the object list references many files not shown here (`viafbdev.o`, `lcd.o`, `ioctl.o`, `viamode.o`, `share.h` consumers, etc.).
- Study notes: This file is the quickest map of subsystem boundaries inside the VIA driver.
