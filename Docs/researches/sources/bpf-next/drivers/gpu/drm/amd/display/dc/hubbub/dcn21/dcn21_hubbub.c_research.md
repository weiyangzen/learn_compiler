# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn21/dcn21_hubbub.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn21/dcn21_hubbub.c`
- Purpose: DCN2.1 HUBBUB adds DCHVM/rIOMMU initialization plus expanded watermark programming for VM-row urgency/stutter/pstate controls.
- Important symbols: `dcn21_dchvm_init` initializes host VM and waits for `RIOMMU_ACTIVE`/`HOSTVM_PREFETCH_DONE`; `hubbub21_program_*_watermarks` mirror each main watermark into corresponding VM-row fields; `hubbub21_apply_DEDCN21_147_wa` rewrites watermark A as a workaround trigger.
- Dependencies: Linux delay helpers, DCN20 VMID setup, DCHVM/HVM registers, and DCN1 self-refresh helpers.
- Integration role: more advanced HUBBUB backend for Renoir-class hardware with DCHVM support and richer arbitration tuning.
- Risks/study notes: there are multiple apparent copy/paste defects: B/C/D frac-urgency updates use `watermarks->a` and cache `hubbub1->watermarks.a`; several VM-row SR-exit writes for B/C/D target `_A`; `hubbub21_program_pstate_watermarks` sets `wm_pending = false` in one lowering branch, which can erase earlier pending state.
