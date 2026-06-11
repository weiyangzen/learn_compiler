# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_dvbt.c`
DVB-T-specific control logic layered atop the common tune/sleep helpers. `x_tune_dvbt_demod_setting` programs bandwidth- and clockmode-dependent demod coefficients and diversity-specific MRC settings; public APIs `...dvbt_tune1`, `...tune2`, `...sleep_setting`, and lock-check helpers manage the DVB-T lifecycle and state transitions. Dependencies include the common `tnrdmd` core and DVB-T monitor functions. Risks are typical for register-script code: many hard-coded coefficient tables, different behavior for single/main/sub modes, and profile selection only happening on the main path after both devices are programmed.
