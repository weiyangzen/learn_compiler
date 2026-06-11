# Research: sources/bpf-next/arch/x86/kernel/cpu/mtrr/centaur.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mtrr/centaur.c`
Legacy Centaur/WinChip MCR backend, maintaining an in-memory shadow `centaur_mcr[]` and programming `MSR_IDT_MCR*`. Key logic is custom free-region selection, type encoding differences between WinChip and WinChip2, and limited type validation (`WRCOMB`, optionally `UNCACHABLE`). Integration is through `centaur_mtrr_ops`. Risk is hardware-specific ambiguity: behavior depends on `centaur_mcr_type`, reserved-mask handling, and non-generic semantics that the rest of the MTRR core assumes are standardized.
