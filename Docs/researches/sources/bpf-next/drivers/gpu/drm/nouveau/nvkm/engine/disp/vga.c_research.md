# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/vga.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/vga.c`
Low-level VGA register access helpers for legacy hardware, abstracting port reads/writes and head-selection quirks through MMIO windows. Important symbols are `nvkm_rdport/wrport`, indexed register helpers (`rdvgas`, `rdvgag`, `rdvgac`), lock/unlock, and owner selection (`nvkm_rdvgaowner`, `nvkm_wrvgaowner`) including chipset-specific tied-head behavior. Dependencies are only the VGA subdev/device layer. Risk is entirely in the hardware-specific conditionals and legacy CR44/tied-mode semantics; this is classic “don’t touch lightly” glue.
