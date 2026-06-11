# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/ramcfg.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/ramcfg.c`
Purpose: resolves RAM configuration strap counts and translated RAMCFG index. Important symbols: `nvbios_ramcfg_count()`, `nvbios_ramcfg_index()`, local `nvbios_ramcfg_strap()`; BIT `'M'` v2 prefers `M0203` matching before falling back to simple translation tables. Dependencies/integration: consumed heavily by init-script RAM-restrict opcodes and memory timing selection. Risks/study: hardware strap reads from `0x101000` are cached in init logic for safety; version 2 behavior is layered and easy to misinterpret.
