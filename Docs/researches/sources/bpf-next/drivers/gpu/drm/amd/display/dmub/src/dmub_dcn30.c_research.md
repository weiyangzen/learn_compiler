# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.c

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.c`
Purpose: DCN3.0 hardware specialization for register metadata plus window/backdoor-load handling. Important symbols are `dmub_srv_dcn30_regs`, the local fb-base translators, `dmub_dcn30_backdoor_load()`, and `dmub_dcn30_setup_windows()`. Dependencies are the DCN3.0/sienna_cichlid headers plus `dmub_dcn20.h`; integration role is ASIC-specific programming of DMUB code/data windows, notably with the comment that CW2-CW7 use hardwired virtual addressing. Risks/study notes: it reuses `dmub_dcn20_use_cached_inbox()` for CW4 behavior, ignores `region6`, and provides no reset/mailbox/gpint functions here, so the effective backend is split across files.
