# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn21/dcn21_hubp.c

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn21/dcn21_hubp.c`
- Purpose: DCN2.1 HUBP adds host-VM deadline workarounds, a more structured surface-flip path, optional DMUB-assisted video flips, and an initialization chicken-bit for a documented ECO fix.
- Important symbols: `apply_DEDCN21_142_wa_for_hostvm_deadline`, `hubp21_program_deadline`, `hubp21_program_requestor`, `hubp21_program_surface_flip_and_addr`, `dmcub_PLAT_54186_wa`, `hubp21_init`, and `dcn21_hubp_funcs`.
- Dependencies/integration: builds on DCN2 helpers, uses `dc_dmub_srv.h` and `dc_wake_and_execute_dmub_cmd` for the `PLAT_54186` workaround, and consumes debug flags via `hubp->ctx->dc->debug.enable_dmcub_surface_flip`.
- Risks/study notes: the deadline workaround intentionally only writes “more aggressive” values when new values are smaller, so register read-modify-write semantics matter; the DMUB flip path is only used for video-progressive surfaces and can diverge from direct register programming if command format changes.
