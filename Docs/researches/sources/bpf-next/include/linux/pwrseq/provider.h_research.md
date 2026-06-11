# Research: sources/bpf-next/include/linux/pwrseq/provider.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pwrseq/provider.h`
Purpose: provider registration/configuration API for power sequencing devices. Important symbols are `pwrseq_power_state_func`, `pwrseq_match_func`, `struct pwrseq_unit_data`, `struct pwrseq_target_data`, `struct pwrseq_config`, registration helpers, and `pwrseq_device_get_drvdata()`. Integration models dependency-ordered units and named targets; risks are dependency ordering correctness, NULL-terminated array conventions, and post-enable callback semantics occurring after lock release.
