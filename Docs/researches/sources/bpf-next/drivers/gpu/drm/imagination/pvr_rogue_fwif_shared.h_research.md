# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_shared.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_shared.h`
- Purpose: shared ABI definitions used by both client and firmware headers, covering basic address/UFO/cleanup structs, shared command prefixes, CCB control, static context-switch register snapshots, PR-buffer state, and context reset reasons.
- Important symbols: `rogue_fwif_dma_addr`, `rogue_fwif_ufo`, `rogue_fwif_cleanup_ctl`, `rogue_fwif_cmd_common`, `rogue_fwif_cmd_geom_frag_shared`, `rogue_fwif_cccb_ctl`, `rogue_fwif_geom_registers_caswitch`, `rogue_fwif_static_rendercontext_state`, `rogue_fwif_static_computecontext_state`, `rogue_fwif_prbuffer`, and `enum rogue_context_reset_reason`.
- Dependencies/integration: includes `pvr_rogue_fwif_shared_check.h` at the end; this header is the lowest common layer consumed by both `pvr_rogue_fwif.h` and `pvr_rogue_fwif_client.h`.
- Integration role: provides the fixed shared-memory primitives and prefixes that allow kernel, userspace, and FW to exchange command data while still letting the kernel patch FW addresses into otherwise client-originated payloads.
- Risks/study notes: several constants cap submission shape (`ROGUE_FWIF_CCB_CMD_MAX_UFOS`, `ROGUE_FWIF_DM_INDEPENDENT_KICK_CMD_SIZE`); the split between shared prefix and GPU-specific body is important to understand command marshaling.
