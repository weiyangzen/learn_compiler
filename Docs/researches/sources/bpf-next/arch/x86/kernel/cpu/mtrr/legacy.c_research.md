# Research: sources/bpf-next/arch/x86/kernel/cpu/mtrr/legacy.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mtrr/legacy.c`
Glue for non-generic legacy MTRR backends on 32-bit systems, choosing the vendor-specific `mtrr_if` and registering suspend/resume save/restore syscore hooks for those CPUs. `mtrr_set_if()`, `mtrr_save()`, `mtrr_restore()`, and `mtrr_register_syscore()` are the main symbols. Integration role is limited but important: generic Intel-style MTRRs do not use this resume path. Risk is low and mostly historical; the code assumes very old CPUs with nonstandard MTRR mechanisms and likely low test coverage.
