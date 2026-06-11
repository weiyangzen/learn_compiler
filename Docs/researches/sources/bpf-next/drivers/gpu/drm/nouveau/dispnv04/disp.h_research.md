# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/disp.h

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/disp.h`
- Purpose: Shared NV04 display data structures, inline hardware-generation predicates, and function declarations for the `dispnv04` subsystem.
- Important symbols/configuration: `struct nv04_crtc_reg`, `struct nv04_mode_state`, `struct nv04_display`, `enum nv04_fp_display_regs`; generation helpers `nv_two_heads()`, `nv_gf4_disp_arch()`, `nv_two_reg_pll()`, `nv_match_device()`.
- Dependencies/integration: `nv04_display(dev)` exposes `nouveau_display(dev)->priv`; state structs are consumed throughout `hw.c`, DFP/TV code, and CRTC save/restore paths; includes BIOS init helper wrapper `nouveau_bios_run_init_table()`.
- Risks: `nv04_crtc_reg` is a large, generation-sensitive register image; readers must know which fields are valid on which chip families. Inline hardware predicates encode policy via device IDs and can be easy to misapply.
- Study notes: This header is the schema for saved/restored display state. Cross-reference every field with the load/save functions in `hw.c`.
