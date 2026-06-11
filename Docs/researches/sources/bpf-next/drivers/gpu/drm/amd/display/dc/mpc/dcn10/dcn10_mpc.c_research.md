# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn10/dcn10_mpc.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/mpc/dcn10/dcn10_mpc.c`
- Purpose: baseline DCN1.0 Multi-Plane Compositor implementation for MPCC tree management, plane insertion/removal, blending, stereo mix, background color, cursor locking, and state reconstruction from hardware.
- Key symbols: `mpc1_insert_plane()`, `mpc1_remove_mpcc()`, `mpc1_mpc_init()`, `mpc1_init_mpcc_list_from_hw()`, `mpc1_update_stereo_mix()`, `mpc1_set_bg_color()`, `mpc1_read_mpcc_state()`, `dcn10_mpc_construct()`.
- Dependencies: register access macros plus shared `mpc`/`mpcc` abstractions. Tree operations rely on linked `mpcc_bot` pointers synchronized with hardware mux registers.
- Integration/risk/study notes: this is the core MPC topology manager. Risks are mostly structural: the code defensively checks against circular linked lists, and hardware/software state must remain in sync when inserting or removing nodes. This file establishes behavior later generations extend rather than replace.
