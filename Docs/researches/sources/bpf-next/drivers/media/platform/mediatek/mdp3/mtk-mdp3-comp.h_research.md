# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-comp.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-comp.h`
- Purpose: central MDP3 component model header; defines register-command macros, component IDs/types, per-component metadata, runtime state, and the `mdp_comp_ops` callback surface used by pipeline stages.
- Important symbols: `MM_REG_*` macros wrap CMDQ packet ops from `mtk-mdp3-cmdq.h`; `enum mtk_mdp_comp_id` is the public engine namespace; `enum mdp_comp_type` groups engines by behavior; `struct mdp_comp`, `mdp_comp_ctx`, and `mdp_comp_ops` are the key control/data abstractions.
- Dependencies/integration: relies on CMDQ packet APIs, V4L2 rectangles, and image IPI structs referenced via pointer fields; exported helpers (`mdp_comp_config`, clock on/off, ctx config) make this the bridge between SoC-specific component tables and runtime pipeline assembly.
- Risks/study notes: `MM_REG_WRITE_MASK`/`POLL_MASK` depend on `ofst##_MASK` being defined by register headers; enum order is ABI-like for internal tables (`MDP_MAX_COMP_COUNT` and `MDP_COMP_TYPE_COUNT` must stay terminal); component lifecycle details live elsewhere.
