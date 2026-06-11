# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgt215.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgt215.c`
**Purpose:** GT215/NVA3-era RAM reclocking and optional link training. **Key symbols/config:** `gt215_link_train_*()` manage a one-time training buffer in VRAM and compute new tap values from `ram_train_result()`; `gt215_ram_calc()` parses BIOS rammap/timing, computes PLL settings, rewrites MRs/timing registers, toggles GPIO-based voltage/ODT, and stages a large script; `gt215_ram_prog()` executes it with PFIFO/CRTC post-fixes. **Dependencies/integration:** Uses GT215 clock helpers, BIOS tables, memx scripting, GPIO, and generic DDR2/DDR3/GDDR3 MR calculators. **Risks/study notes:** The interplay of display blanking, PLL switching, self-refresh, and optional training makes this backend delicate.
