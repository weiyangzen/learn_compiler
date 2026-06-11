# Research: sources/bpf-next/drivers/gpu/drm/panel/Makefile

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/Makefile`
- Purpose: maps `CONFIG_DRM_PANEL_*` symbols to concrete panel object files.
- Important symbols/configuration: `obj-$(CONFIG_...) += panel-....o` entries; one core symbol (`DRM_PANEL_ILITEK_ILI9806E_CORE`) builds a shared object used by two frontends.
- Dependencies: Kbuild object selection.
- Integration role: the file is the exact build manifest tying `Kconfig` choices to compilation units and module naming.
- Risks: filename/symbol mismatches are easy to introduce; here the Makefile is authoritative for object names such as `panel-asus-z00t-tm5p5-n35596.o`.
- Study notes: useful for quickly checking which config symbol owns a source file and whether a driver is monolithic or split.
