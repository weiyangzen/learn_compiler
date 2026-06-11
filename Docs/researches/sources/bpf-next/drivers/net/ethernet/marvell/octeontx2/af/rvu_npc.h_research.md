# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc.h

Source group: `group-002539-7a5de4e13f98`
Grouped report: `Docs/researches/groups/group-002539-7a5de4e13f98_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc.h`
- Purpose: small internal header exposing a few NPC helpers across AF source files.
- Important symbols: `npc_enable_mask()`, `npc_load_kpu_profile()`, `npc_config_kpuaction()`, `npc_fwdb_prfl_img_map()`, and MCAM bitmap mutators `npc_mcam_{set,clear}_bit()`.
- Dependencies: relies on `struct rvu`, `struct npc_mcam`, and KPU profile types defined elsewhere.
- Integration role: bridges parser-profile code in `rvu_npc.c` with other AF modules without exporting the whole implementation surface.
- Risks: very small API, but it must stay synchronized with definitions in `rvu_npc.c`; the `Copyright (C) 2026` line is inconsistent with neighboring files and may just be a header typo.
- Study notes: this header mainly signals which helpers are intended to be shared internally.
