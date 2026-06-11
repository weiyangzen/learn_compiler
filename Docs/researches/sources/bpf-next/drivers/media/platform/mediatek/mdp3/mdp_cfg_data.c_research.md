# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_cfg_data.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mdp_cfg_data.c`
- Purpose: SoC configuration database for MDP3: component ids, infra device matches, mutex routing, per-component metadata, supported formats, limits, pipe mapping, and exported driver-data objects.
- Important symbols: `mt8183_mdp_driver_data`, `mt8188_mdp_driver_data`, `mt8195_mdp_driver_data`; component tables `*_mdp_comp_data[]`; format tables `mt8183_formats[]` and `mt8195_formats[]`; helper lookups `mdp_cfg_get_id_inner()`, `mdp_cfg_get_id_public()`, `mdp_cfg_comp_is_dummy()`.
- Dependencies: `mtk-img-ipi.h`, `mtk-mdp3-cfg.h`, `mtk-mdp3-core.h`, `mtk-mdp3-comp.h`, `mtk-mdp3-regs.h`.
- Integration role: central declarative source used by probe, component discovery, format negotiation, mutex programming, and pipeline construction.
- Risks: MT8188 uses `MT8195`-named config in several places and `#define MT8188 8195` appears elsewhere, so platform discrimination is intentionally collapsed in some paths; table correctness is critical and hard to validate locally.
- Study notes: component data entries bundle match info, clock/reg metadata, and optional blend-helper metadata, which later drives companion-clock and mutex behavior.
