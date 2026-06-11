# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/hw.c

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/hw.c`
- Purpose: Low-level NV04 display hardware access helpers plus full VGA/RAMDAC/PTV state save/restore and PLL decoding utilities.
- Important symbols/configuration: VGA helpers (`NVWriteVgaSeq`, `NVReadVgaGr`, `NVSetOwner`, `NVBlankScreen`), PLL path (`nouveau_hw_get_pllvals()`, `nouveau_hw_pllvals_to_clk()`, `nouveau_hw_get_clock()`), font save/restore (`nouveau_hw_save_vga_fonts()`), full state save/load (`nouveau_hw_save_state()`, `nouveau_hw_load_state()`).
- Dependencies/integration: Works against `nv04_mode_state`/`nv04_crtc_reg`; uses `nvif` register access, BIOS PLL tables, clock programming via `nvkm_clk`, and many register constants from `nvreg.h`.
- Risks: Save/restore order is hardware-critical; comments document lockups on bad VPLLs, early FP clock access, and retrace-sensitive register writes. Bugs here can break suspend/resume, VT restore, or even hang hardware.
- Study notes: Separate mental model into four buckets: PLL decoding, VGA font preservation, VGA/extended CRTC save-restore, and RAMDAC/PTV state save-restore. The comments are essential, not decorative.
