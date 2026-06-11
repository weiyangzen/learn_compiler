# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_riscv_pri.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_riscv_pri.h`
Minimal GH100 RISC-V private register header exposing the CPU control register’s `HALTED` bit and init values. It integrates into firmware bring-up/debug paths that poll core state; risk is low but the file is intentionally narrow and does not describe control actions beyond status observation.
