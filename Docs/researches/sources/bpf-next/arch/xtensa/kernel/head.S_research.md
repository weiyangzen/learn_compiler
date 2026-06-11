# Research: sources/bpf-next/arch/xtensa/kernel/head.S

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/head.S`
Purpose: primary CPU bootstrap. Key symbols: `_start`, `_startup`, `_SetupMMU`, `start_info`, `swapper_pg_dir`, secondary boot branch, optional hotplug `cpu_restart`. Dependencies: MMU/cache init macros, vector base, SMP/XIP options, boot relocation table. Integration role: earliest architecture bringup before `init_arch`/`start_kernel`. Risks/study notes: assumes loader placed image correctly; cache/MMU/vector ordering is critical.
