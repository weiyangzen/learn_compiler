# Research: sources/bpf-next/arch/loongarch/include/asm/lbt.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/lbt.h`
Manages LoongArch Binary Translation (LBT) state ownership, save/restore, and user-context transfer. It mirrors the FPU ownership model with `enable_lbt`, `own_lbt`, `lose_lbt`, `init_lbt`, and live-context flag checks, all gated by runtime `cpu_has_lbt` and optional `CONFIG_CPU_HAS_LBT`. Integration is task-switch and exception handling for translation state; the key study point is parity with FPU state handling.
