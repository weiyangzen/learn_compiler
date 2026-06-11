# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_hwseq.h

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_hwseq.h`
- Purpose: declaration surface for DCN3.1-specific hwseq behavior.
- Important symbols: prototypes for init, DSC/HUBP/plane PG control, infoframe update, Z10 save/restore, sys ctx init, reset wrapper, backlight level, HPO setup, and static-screen control.
- Dependencies/integration: used by `dcn31_init.c` and later generations that inherit pieces of DCN3.1 behavior.
- Risks/study notes: presence of `dcn31_is_abm_supported` and `dcn31_init_pipes` declarations without visible implementations here implies reuse or implementation elsewhere outside the provided subset.
