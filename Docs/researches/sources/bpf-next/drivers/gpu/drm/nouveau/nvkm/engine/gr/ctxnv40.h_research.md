# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv40.h

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv40.h`
- Purpose: Support header for NV40 context-program generation.
- Important symbols: `struct nvkm_grctx` holds either program-generation or value-fill state; `cp_out()`, `cp_lsr()`, `cp_ctx()`, `cp_name()`, `_cp_bra()`, `_cp_wait()`, `_cp_set()`, `cp_pos()`, and `gr_def()` are the small DSL used by `ctxnv40.c`.
- Dependencies: Relies on opcode/flag macros defined before inclusion in `ctxnv40.c`, on `nvkm_wo32`, and on `BUG_ON`.
- Integration role: Encapsulates the instruction encoding and context-value cursor management so `ctxnv40.c` can describe the microcode declaratively.
- Risks and study notes: The helpers are mode-sensitive and silently no-op in the wrong mode. `cp_name()` backpatches unresolved branches through a 32-entry label table, and `cp_ctx()` assumes the 0x00400000 register base and the NV40 context instruction format.
