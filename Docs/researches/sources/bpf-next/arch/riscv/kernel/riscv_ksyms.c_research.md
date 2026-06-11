# Research: sources/bpf-next/arch/riscv/kernel/riscv_ksyms.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/riscv_ksyms.c`
Exports low-level memory routines for modules: `memset`, `memcpy`, `memmove` and their `__mem*` variants. There is no logic beyond symbol export.

Integration role is module ABI surface for assembly/runtime helpers. Risk is negligible here; the real dependency is that module code may rely on these symbols remaining exported.
