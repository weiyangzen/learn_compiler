# Research: sources/bpf-next/include/linux/platform_data/regulator-haptic.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/regulator-haptic.h`
Purpose: platform data for a regulator-backed haptic device. Key symbol: `struct regulator_haptic_data { max_volt, min_volt }`. Integration role is constraining motor drive voltage range. Risks/study: comment says units are microvolts; sparse API leaves sequencing/current behavior elsewhere.
