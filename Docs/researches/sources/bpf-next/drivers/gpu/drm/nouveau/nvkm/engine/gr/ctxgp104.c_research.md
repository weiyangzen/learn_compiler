# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp104.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp104.c`
- Purpose: GP104 is a pure constant-selection wrapper around existing Pascal helpers.
- Important symbols: Only `gp104_grctx` exists. It matches GP102’s helper set and sizing (`attrib_nr_max=0x4b0`, `attrib_nr=0x320`, `gfxp_nr=0xba8`) but omits the GP102-specific `r408840` hook.
- Dependencies: Entirely inherited from `gk104`, `gm107`, `gm200`, `gp100`, and `gp102`.
- Integration role: Chipset binding with no local algorithms or table data.
- Risks and study notes: Because there is no local logic, the notable information is the chosen constants and omitted hooks. Any mismatch between GP104 hardware and GP102 helper assumptions would be invisible in this file.
