# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf119.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf119.c`
- Purpose: GF119 is another table-heavy chipset binding, but it also exports several reusable init blocks that later GF117/GK104/GK110 code imports.
- Important symbols: `gf119_grctx_init_icmd_0` expands some ranges compared with GF110; `gf119_grctx_init_90c0_0` is a custom method block; `gf119_grctx_init_fe_0`, `*_prop_0`, `*_gpc_unk_1`, `*_crstr_0`, and `*_sm_0` are reusable register tables; `gf119_grctx` reuses `gf108_grctx_generate_attrib()`.
- Dependencies: Depends on `ctxgf100.h` shared helpers and on tables from `gf108` and `gf110`; later files in this manifest depend back on the reusable `gf119_*` init blocks defined here.
- Integration role: Acts both as a chipset implementation and as a library of mid-generation table fragments for later chips.
- Risks and study notes: The main maintenance issue is transitive reuse: changing a `gf119_grctx_init_*` table may affect `gf117`, `gk104`, and `gk110`. Review should treat exported const tables as shared ABI-like data within the driver.
