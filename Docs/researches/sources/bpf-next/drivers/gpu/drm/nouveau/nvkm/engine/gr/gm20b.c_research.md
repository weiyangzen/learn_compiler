# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/gm20b.c

Source group: `group-001743-b75fe6a57501`
Grouped report: `Docs/researches/groups/group-001743-b75fe6a57501_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/gm20b.c`
Purpose: Tegra Maxwell variant combining secure-boot-aware ACR descriptors with the GK20A-style firmware/state loader path. Important symbols: `gm20b_gr_acr_bld_{write,patch}`, exported `gm20b_gr_fecs_acr`, `gm20b_gr_init_gpc_mmu()` with a non-secure-boot bypass, `gm20b_gr_set_hww_esr_report_mask()`, and `gm20b_gr_load()`. Integration/risk/study notes: the runtime path is mostly `gk20a_gr_init()` plus GM200-like topology data; the main risk is the explicit “bypass secure boot” fallback, which even warns that failure is expected if the write does not stick.
