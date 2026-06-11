# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_serdes.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_serdes.c`
- Purpose: configures DP SERDES TX voltage/pre-emphasis and switches SERDES link rate.
- Important symbols/config: `serdes_tx_cfg[4][4]` maps DP training levels to PMA de-emphasis words; `hibmc_dp_serdes_rate_switch()` writes both lane rate registers and waits for `DP_SERDES_DONE`; init seeds both lanes with `VOL0/PRE0` and defaults to 8.1 Gbps encoding.
- Dependencies: `FIELD_GET`/`FIELD_PREP`, SERDES register definitions from `dp_reg.h`, link-rate scale constant from `dp_config.h`.
- Integration role: physical-layer backend for link training and hardware initialization.
- Risks/study notes: ragged initializer leaves unsupported voltage/pre-emphasis combinations as zero and returns `-EINVAL`; only two lanes are explicitly written; success is determined by a single shared lane-status register.
