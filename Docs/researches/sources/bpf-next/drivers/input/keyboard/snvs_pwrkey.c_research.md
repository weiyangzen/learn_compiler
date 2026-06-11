# Research: sources/bpf-next/drivers/input/keyboard/snvs_pwrkey.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/snvs_pwrkey.c`
i.MX SNVS ON/OFF power-key driver using a syscon regmap. The IRQ handles `SNVS_LPSR_SPO`, old silicon (`minor_rev == 0`) synthesizes press+release immediately, and newer silicon arms a timer that polls `SNVS_HPSR_BTN` to emit stable press/release transitions. Integration is OF-only (`fsl,sec-v4.0-pwrkey`) with optional `linux,keycode`, `power-off-time-sec`, and wake IRQ setup; main caveat is that observable behavior depends on silicon revision and timer-driven follow-up rather than a single interrupt state read.
