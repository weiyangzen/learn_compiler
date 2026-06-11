# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk208.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk208.c`
- Purpose: GK208 is another late-Kepler derivative with its own register tables but mostly inherited runtime behavior.
- Important symbols: Large local table set for `icmd`, `fe`, `ds`, `pd`, `rstr2d`, `be`, `prop`, `gpc_unk_1`, `setup`, `crstr`, `gpm`, `tex`, `sm`, and `cbm`; `gk208_grctx` selects a much smaller `bundle_min_gpm_fifo_depth` (`0xc2`) and `bundle_token_limit` (`0x200`).
- Dependencies: Reuses `gk110_grctx_pack_mthd`, `gk110` PRI/CWD/GPC unknown table, `gk104` SCC/PES helpers, `gf117` attribute and ROP mapping helpers, and GK104 runtime hooks.
- Integration role: Primarily a data-selection file for GK208-specific register defaults while staying on the GK104/GK110 runtime model.
- Risks and study notes: No custom runtime functions appear here, so review should focus on table differences: DS/PD/BE/SM/CBM values and the smaller bundle tuning constants are the visible hardware-specific pieces.
