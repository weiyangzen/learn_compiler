# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm20b.c

Source group: `group-001741-f00ff8dfb154`
Grouped report: `Docs/researches/groups/group-001741-f00ff8dfb154_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm20b.c`
- Purpose: Another custom-main variant, similar in shape to GK20A but using GM200-style SM/TPC configuration.
- Important symbols: `gm20b_grctx_generate_main()` handles idle timeout suppression, shared attrib/unkn/floorsweep setup, zeroes `0x4064d0..`, writes `0x405b00`, copies `0x410108|0x80000000` into `0x408908`, computes and writes `0x4041c4`, and calls `gm200_grctx_generate_smid_config()`.
- Dependencies: Uses `gk104_grctx_generate_unkn`, `gm107_grctx_generate_bundle/pagepool/attrib/attrib_cb/sm_id`, `gf117_grctx_generate_rop_mapping`, and `gm200_grctx_generate_smid_config`.
- Integration role: Tegra-style streamlined bring-up path for GM20B with no visible table packs, just the sequencing logic and a compact vtable.
- Risks and study notes: Like GK20A, this duplicates sequencing logic rather than composing more granular hooks. That makes it easy for behavior to drift from the generic `gf100_grctx_generate_main()` path.
