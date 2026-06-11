# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv50.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv50.c`
- Purpose: NV50-family VRAM discovery, timing derivation, mode-register setup, reclocking script construction, and RAM object creation for the framebuffer subdevice.
- Important symbols: `struct nv50_ramseq` caches all hwsq-accessed registers; `struct nv50_ram` embeds `nvkm_ram`; `nv50_ram_timing_calc()` and `nv50_ram_timing_read()` derive the `0x100220..0x100240` timing block; `nv50_ram_calc()` is the main reclock planner; `nv50_ram_prog()`/`nv50_ram_tidy()` execute or discard the script; `nv50_fb_vram_rblock()` estimates allocator block size from controller geometry; `nv50_ram_ctor()`/`nv50_ram_new()` determine RAM type, size, ranks, and initialize register descriptors.
- Dependencies/integration: pulls BIOS perf/pll/rammap/timing tables, GPIO control, PLL calculation, GDDR3 MR calculation, and hwsq macros from `ramseq.h`; exported through `nv50_ram_func` as the NVKM RAM backend.
- Risks/study notes: heavily reverse-engineered with many magic registers/bitfields and chipset conditionals; only GDDR3 MR calculation is wired despite DDR2 timing support; several `-ENOSYS`/`-EINVAL` exits are data-dependent; comments explicitly flag uncertain behavior.
