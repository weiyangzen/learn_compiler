# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_m2m.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_m2m.h`
- Purpose: small public header for legacy MDP mem2mem registration and state helpers.
- Important symbols: `mtk_mdp_ctx_state_lock_set()`, `mtk_mdp_register_m2m_device()`, `mtk_mdp_unregister_m2m_device()`.
- Dependencies: `struct mtk_mdp_ctx`/`struct mtk_mdp_dev` from core header through includers.
- Integration role: lets core and watchdog code interact with the mem2mem layer without exposing the whole implementation.
- Risks: very thin API; most semantics stay implicit in `mtk_mdp_m2m.c`.
- Study notes: only the state-setter is exported, not a state-clearer/checker.
