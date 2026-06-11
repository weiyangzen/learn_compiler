# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk20a.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk20a.c`
- Purpose: GK20A overrides the main context-generation sequence instead of supplying register tables.
- Important symbols: `gk20a_grctx_generate_main()` performs MMIO setup, saves/restores idle timeout (`0x404154`), calls shared attrib/unkn/floorsweep helpers, clears `0x4064d0..`, writes `0x405b00`, sets bit `0x08000000` in `0x5044b0`, then loads methods/icmd/pagepool/bundle; `gk20a_grctx` only provides hook bindings and sizing constants.
- Dependencies: Uses `ctxgf100.h`, `gf100.h`, `gk104_grctx_generate_unkn`, `gk104_grctx_generate_bundle`, `gk104_grctx_generate_pagepool`, `gf117_grctx_generate_attrib`, `gf117_grctx_generate_rop_mapping`, and `gk104_grctx_generate_alpha_beta_tables`.
- Integration role: Special-case Tegra-style bring-up path with a custom sequencing function, not a new table pack set.
- Risks and study notes: This path duplicates some logic seen later in `gm20b_grctx_generate_main()`. Because it bypasses visible hub/gpc/tpc pack assembly, its correctness depends heavily on external state and shared helper side effects.
