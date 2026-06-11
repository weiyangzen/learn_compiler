# Research: sources/bpf-next/arch/s390/mm/page-states.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/page-states.c`
- Purpose: CMMA-backed page state hints for guests, marking freed pages unused and allocated pages stable.
- Important symbols: exported boot-preserved `cmma_flag`, plus `arch_free_page()` and `arch_alloc_page()`.
- Dependencies/config: relies on s390 page-state instructions/helpers like `__set_page_unused`, `__set_page_stable_dat`, and `__set_page_stable_nodat`.
- Integration role: tiny arch hook from page allocator into hypervisor page-state hinting.
- Risks: behavior changes based solely on `cmma_flag` values `0/1/2+`; callers get no error reporting if hardware support is absent or disabled.
- Study notes: mode `cmma_flag < 2` uses DAT-based stable marking, otherwise no-DAT stable marking.
