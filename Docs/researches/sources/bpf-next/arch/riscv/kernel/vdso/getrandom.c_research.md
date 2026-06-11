# Research: sources/bpf-next/arch/riscv/kernel/vdso/getrandom.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/vdso/getrandom.c`
Thin C wrapper exposing `__vdso_getrandom()` and delegating to `__cvdso_getrandom()`. It exists only when `CONFIG_VDSO_GETRANDOM` is enabled through build rules.

Integration role is VDSO userspace ABI. Risk is negligible in this file; the heavy lifting is elsewhere.
