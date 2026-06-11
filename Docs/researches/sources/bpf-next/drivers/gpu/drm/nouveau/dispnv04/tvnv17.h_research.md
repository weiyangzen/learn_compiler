# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv17.h

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv17.h`
- Purpose: Shared state/types/helpers for the NV17 TV encoder implementation.
- Important symbols/configuration: `struct nv17_tv_state`, `enum nv17_tv_norm`, `struct nv17_tv_encoder`, `nv17_tv_norms[]`, `get_tv_norm(enc)`, inline PTV/TV-encoder read-write helpers and `nv_load_ptv`/`nv_save_ptv` macros.
- Dependencies/integration: Used by both `tvnv17.c` and `tvmodesnv17.c`; bridges high-level TV logic with PTV register access and saved state representation.
- Risks: Encodes a large state image and relies on macro-generated register names; small mistakes in these macros propagate widely.
- Study notes: This header is the contract for NV17 TV support. Read it together with `tvmodesnv17.c` to understand state layout and norm selection.
