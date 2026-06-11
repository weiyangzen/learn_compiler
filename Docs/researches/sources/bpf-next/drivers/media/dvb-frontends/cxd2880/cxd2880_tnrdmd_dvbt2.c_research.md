# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt2.c`
DVB-T2-specific control logic, paralleling the DVB-T file but with more mode metadata and PLP handling. `x_tune_dvbt2_demod_setting` loads large bandwidth/clockmode parameter sets, `dvbt2_set_profile` selects BASE/LITE/ANY behavior, and public APIs handle tune stages, sleep behavior, lock checks, PLP selection, diversity FEF setup, and L1-post validity. Dependencies include common core plus DVB-T2 monitor helpers. Risks: more complex profile gating, explicit rejection of `PROFILE_ANY` in diversity-main mode, and several behaviors depend on whether L1-post is already valid.
