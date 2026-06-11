# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_amp_coeff_tables.h

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_amp_coeff_tables.h`
This header is pure data/configuration: `RT1308_MAX_BQ_REG`, `RT1316_MAX_BQ_REG`, and two static coefficient byte arrays `dell_0a5d_bq_params` and `dell_0b00_bq_params` used by `soc_sdw_rt_amp.c`. The arrays are encoded register/data triplets for DMI-matched Dell systems and are guarded with `__maybe_unused`, so they are compile-time assets rather than runtime logic. Study note: their consumers treat them as opaque firmware-style payloads; correctness depends on count/size handling in the C file, not here.
