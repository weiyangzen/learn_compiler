# Research: sources/bpf-next/arch/nios2/kernel/prom.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/prom.c`
Purpose: early devicetree selection and scanning. `early_init_devtree()` chooses DTB from a physical config address, built-in blob, or passed parameter, then calls `early_init_dt_scan()`. Integration role: boot-time hardware description source; risk: address selection is config-conditional and assumes valid headers before dereference.
