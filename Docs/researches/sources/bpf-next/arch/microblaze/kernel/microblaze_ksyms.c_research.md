# Research: sources/bpf-next/arch/microblaze/kernel/microblaze_ksyms.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/microblaze_ksyms.c`
Exports architecture helpers to modules: `_mcount`, copy/user helpers, optional optimized memcpy/memmove, `mbc`, compiler runtime routines, and MB manager entry points. Integration is module symbol ABI; risk is conditional export surface changing with config.
