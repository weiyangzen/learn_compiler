# Research: sources/bpf-next/drivers/gpu/drm/gma500/gma_display.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/gma_display.c`
Purpose: generic display-pipeline support shared across gma500 variants: connector type queries, base address updates, LUT programming, CRTC DPMS/prepare/commit/disable/destroy, cursor handling, page flips, save/restore, encoder helpers, and PLL search utility. Important symbols: `gma_pipe_set_base`, `gma_crtc_dpms`, cursor set/move, `gma_crtc_page_flip`, `gma_crtc_save/restore`, `gma_find_best_pll`, and exported `gma_crtc_funcs`. Dependencies/integration: called from chip-specific CRTC helpers and output code; uses GEM pinning, power management wrappers, and register maps stored in `dev_priv`. Risks/study notes: relies on legacy helper APIs and synchronous waits, unpins old framebuffers after base updates, and contains chip-conditionals (`IS_PSB`, `IS_CDV`) inside otherwise generic code.
