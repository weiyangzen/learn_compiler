# Research: sources/bpf-next/include/linux/platform_data/wkup_m3.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/wkup_m3.h`
Purpose: TI wakeup-M3 remoteproc reset hooks. Key symbols: `struct wkup_m3_platform_data { reset_name, assert_reset, deassert_reset }`. Integration role is letting the remoteproc driver use SoC-specific reset-controller glue. Risks/study: reset naming must match the platform’s reset provider conventions.
