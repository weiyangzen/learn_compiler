# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn42/dcn42_hubp.h

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn42/dcn42_hubp.h`
Purpose: DCN4.2 HUBP header declaring the few new entry points and the updated 3D LUT field inventory.

Important symbols/configuration: `HUBP_MASK_SH_LIST_DCN42` extends `HUBP_MASK_SH_LIST_DCN35` with 3D LUT FL config/bias/scale and control fields, including the new `HUBP_3DLUT_MPC_WIDTH` and renamed crossbar select fields `{B,G,R}`. Declares `hubp42_construct`, `hubp42_program_3dlut_fl_crossbar`, `hubp42_program_3dlut_fl_config`, `hubp42_read_state`, `hubp42_program_requestor`, and `hubp42_setup`.

Dependencies/integration: Includes only `dcn35/dcn35_hubp.h`, so DCN4.2 here is expressed as an extension of the DCN3.5 mask list even though the implementation also depends heavily on DCN401 code.

Risks/study notes: The header shows the register-field rename split for 3D LUT crossbar controls; mixing this with DCN401 helpers requires care. The narrow include chain hides some of the real implementation dependency graph.
