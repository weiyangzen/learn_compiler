# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn35/dcn35_hubbub.c

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn35/dcn35_hubbub.c`
- Purpose: DCN3.5 refinement over DCN32/31, mainly adding Z8 watermark handling, fine-grain clock gating control, DCHVM bring-up, and slightly different request/arbiter programming.
- Important symbols/configuration: `DCN35_CRB_SEGMENT_SIZE_KB = 64`; `hubbub35_program_stutter_z8_watermarks()` explicitly programs `*_Z8_*` enter/exit banks; `hubbub35_get_dchub_ref_freq()` self-recovers by enabling the global timer if disabled; `hubbub35_program_watermarks()` reuses DCN32 watermark writers, then sets `ARB_SAT_LEVEL`, `ARB_MIN_REQ_OUTSTAND_COMMIT_THRESHOLD`, and host-VM QoS threshold; `hubbub35_init()` configures FGCG, SDPIF, outstanding requests, and clears `watermarks.a.cstate_pstate`; `dcn35_dchvm_init()` sequences HOSTVM/rIOMMU init, prefetch, and gating changes.
- Dependencies: layers on DCN30/31/32 helpers and uses `hubbub32_force_usr_retraining_allow()`, `dcn32_program_det_size()`, `hubbub32_force_wm_propagate_to_pipes()`.
- Integration role: bridges DCN32-era watermark logic with newer host-VM and Z8/deeper-power-state behavior, and is directly reused by DCN42 for several ops.
- Risks/study notes: DCHVM init is hardware-sequencing sensitive and depends on polling `RIOMMU_ACTIVE`/`HOSTVM_PREFETCH_DONE`. `hubbub35_get_dchub_ref_freq()` mutates hardware on an error path, which is helpful for bring-up but can obscure original failure conditions.
