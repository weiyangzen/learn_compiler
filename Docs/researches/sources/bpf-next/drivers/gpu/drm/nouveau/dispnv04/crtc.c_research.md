# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/crtc.c

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/crtc.c`
- Purpose: Main NV04-era CRTC implementation, spanning VGA timing programming, PLL setup, DPMS, framebuffer pin/swap, gamma LUT loading, cursor management glue, and page-flip emission/completion.
- Important symbols/config: Key routines include `nv_crtc_mode_set_vga()`, `nv_crtc_mode_set_regs()`, `nv_crtc_calc_state_ext()`, `nv04_crtc_do_mode_set_base()`, `nv04_crtc_page_flip()`, and lifecycle hooks `prepare`, `commit`, `save`, `restore`, `destroy`; `nv04_page_flip_state` tracks deferred flip completion. Primary plane uses non-atomic helpers and formats `XRGB8888`, `RGB565`, `XRGB1555`.
- Dependencies/integration: Pulls in much of Nouveau’s legacy stack: VGA/CRTC/RAMDAC helpers, BIOS PLL parsing, NVIF events, TTM/BO pinning, channel push submission, vblank events, and arbitration from `arb.c`.
- Risks/study notes: This is old non-atomic DRM code with substantial hardware cargo-culting and per-family branches; framebuffer pinning/unpinning, page-flip fencing, and register sequencing are all correctness-critical. Many saved/restored scratch bits are poorly documented, so behavior is stable by convention rather than specification.
