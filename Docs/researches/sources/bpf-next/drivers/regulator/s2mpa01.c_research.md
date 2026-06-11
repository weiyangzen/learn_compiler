# Research: sources/bpf-next/drivers/regulator/s2mpa01.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/s2mpa01.c`
- Purpose: Samsung S2MPA01 PMIC regulator driver covering 26 LDOs and 10 bucks with per-buck ramp-delay handling.
- Key symbols/config: `s2mpa01_info` stores shared ramp delays for groups of bucks; `get_ramp_delay()` compresses microvolt-per-microsecond inputs into 2-bit hardware encoding; `s2mpa01_set_ramp_delay()` updates shared ramp registers with coupling between BUCK1/6, 2/4, and 8/9/10; descriptor macros define large static rail tables.
- Dependencies/integration/risk notes: platform child of Samsung MFD, using `iodev->regmap_pmic`; integration is straightforward registration loop in `s2mpa01_pmic_probe()`; main study risk is hardware coupling hidden in software grouping, where changing one rail’s ramp may silently change another rail’s effective timing.
