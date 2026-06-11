# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn32/dcn32_hubbub.h

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn32/dcn32_hubbub.h`
- Purpose: DCN32 register-field declaration header matching the new implementation surface.
- Important symbols/configuration: `HUBBUB_MASK_SH_LIST_DCN32` adds global timer enable/reset, watermark change control, arbiter DF outstanding thresholds, USR retraining control/watermarks, UCLK/FCLK pstate watermark fields, SDPIF rate limiting, and MALL status fields.
- Dependencies: includes `dcn21/dcn21_hubbub.h`; function prototypes expose the new DCN32-only helpers for urgent/stutter/pstate/usr programming, DET/COMPBUF programming, request limiting, MALL query, and initialization.
- Integration role: this is the schema that lets the DCN32 code bind register accessors to the generic HUBBUB ops table.
- Risks/study notes: there is no explicit `HUBBUB_REG_LIST_DCN32` here, so the visible specialization is mostly through mask/shift expansion and function entry points.
