# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn31/dcn31_hubbub.c

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn31/dcn31_hubbub.c`
- Purpose: first substantial DCN3.1 HUBBUB implementation. It adds CRB/DET/COMPBUF sizing, full watermark programming, DCC capability calculation, DCHUB VM setup, reference clock discovery, pstate verification, and init hooks.
- Important symbols/configuration: `DCN31_CRB_SEGMENT_SIZE_KB = 64`; `dcn31_init_crb()`, `dcn31_program_det_size()`, `dcn31_program_compbuf_size()` manage return-buffer partitioning; `convert_and_clamp()` converts ns to refclk cycles; `hubbub31_program_*_watermarks()` update A/B/C/D watermark banks; `hubbub31_get_dcc_compression_cap()` derives DCC modes from format, swizzle, scan direction, and detile-buffer limits; `hubbub31_init_dchub_sys_ctx()` programs FB/AGP apertures and VMID 0/15; `hubbub31_verify_allow_pstate_change_high()` probes a debug register and can force pstate allow to avoid hangs.
- Dependencies: depends on DCN30 base APIs plus many inherited helpers (`hubbub2_*`, `hubbub21_*`, `hubbub1_*`, `dcn20_vmid_setup`, `dcn21_dchvm_init`). Uses debug flags from `hubbub->ctx->dc->debug`.
- Integration role: this file defines the operational template later reused by DCN32/35/42, especially for buffer segmentation, watermark sequencing, and DCC capability logic.
- Risks/study notes: watermark updates intentionally defer lowers unless `safe_to_lower` is true, so callers must respect a two-phase update model. Visible bug risk: in `hubbub31_program_pstate_watermarks()`, the B-state “lower pending” path sets `wm_pending = false` rather than `true`, unlike other states. The pstate-force recovery path trades correctness for hang avoidance and is worth tracing in bring-up/debug scenarios.
