# Research: sources/bpf-next/drivers/gpu/drm/tve200/tve200_drv.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/tve200/tve200_drv.c`
- Purpose: platform DRM driver bootstrap: allocate `drm_device`, acquire clocks/MMIO/IRQ, set up panel bridge and modeset, register DRM device, and handle teardown.
- Key symbols: `tve200_modeset_init`, `tve200_probe/remove/shutdown`, `tve200_drm_driver`, OF match table.
- Dependencies/integration: relies on `drm_of_find_panel_or_bridge`, panel bridge helpers, simple display pipe attach, fbdev DMA helpers, and IRQ/display logic from companion file.
- Risks: code rejects non-panel bridges in this subset; pixel clock is acquired but only enabled later by display enable path; cleanup ordering matters around bridge removal and mode config cleanup.
