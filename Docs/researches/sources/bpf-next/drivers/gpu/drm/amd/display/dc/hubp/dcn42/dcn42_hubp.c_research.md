# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn42/dcn42_hubp.c

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn42/dcn42_hubp.c`
Purpose: DCN4.2 HUBP specialization. It builds on DCN4.0.1 but changes deadline/requestor programming, adds meta-surface programming in flips, changes 3D LUT crossbar field names, and keeps DCN3.5-style pixel-format/FGCG logic.

Important symbols/configuration: `hubp42_set_fgcg`, `hubp42_init`, and `hubp42_program_pixel_format` mirror DCN3.5 logic; `hubp42_program_deadline` differs from DCN401 by writing `HUBPREQ_DEBUG_DB = 0`; `hubp42_program_requestor` restores explicit meta-chunk programming in request-size config; `hubp42_setup` uses `hubp401_vready_at_or_After_vsync` but local requestor/deadline programming; `hubp42_program_surface_config` reuses older `hubp3`/`hubp2` helpers rather than DCN401’s simplified path; `hubp42_program_3dlut_fl_crossbar` uses `HUBP_3DLUT_CROSSBAR_SEL_{R,G,B}` fields; `hubp42_program_3dlut_fl_config` adds `HUBP_3DLUT_MPC_WIDTH`; `hubp42_program_surface_flip_and_addr` is a DCN401-like flip path extended to program meta surface addresses for graphics, video, stereo, and RGBEA; `hubp42_read_state` extends `hubp401_read_state` with 3D LUT readback. `dcn42_hubp_funcs` wires the vtable.

Dependencies/integration: Reuses DCN401 setup pieces, DCN35 pixel-format behavior, and older DCN3.x helpers. It is a hybrid generation file rather than a clean derivation from DCN401 only.

Risks/study notes: The vtable assigns `.hubp_program_3dlut_fl_config` twice; the second assignment to `hubp401_program_3dlut_fl_config` would overwrite `hubp42_program_3dlut_fl_config` in C initialization, making the local MPC-width extension effectively dead. That is the clearest visible bug in this subset. The hybrid reuse pattern also increases drift risk against DCN401 behavior.
