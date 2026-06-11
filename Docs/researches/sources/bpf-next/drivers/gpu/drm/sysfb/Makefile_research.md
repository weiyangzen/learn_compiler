# Research: sources/bpf-next/drivers/gpu/drm/sysfb/Makefile

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sysfb/Makefile`
Purpose: build wiring for sysfb helper objects and per-firmware DRM drivers.

- Important symbols/config: `drm_sysfb_helper-y` aggregates `drm_sysfb.o` and `drm_sysfb_modeset.o`, optionally `drm_sysfb_screen_info.o`; module object selection follows Kconfig symbols.
- Dependencies: `CONFIG_SCREEN_INFO` and per-driver config symbols.
- Integration role: produces a reusable helper object plus standalone drivers for coreboot/EFI/OF/simplefb/VESA.
- Risks/study notes: `drm_sysfb_screen_info.o` is conditionally compiled, so any caller using its APIs must be protected by `#if defined(CONFIG_SCREEN_INFO)` as done in the header.
