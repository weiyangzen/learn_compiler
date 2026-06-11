# Research: sources/bpf-next/arch/powerpc/platforms/pseries/vas.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/vas.c`
Implements the pseries VAS user API backend: hypervisor capability queries, window allocate/modify/deallocate HCALL wrappers, per-window fault IRQ handling, and DLPAR/migration-driven credit reconfiguration. Key integration points are `vops_pseries`, `vas_register_api_pseries()`, `pseries_vas_dlpar_cpu()`, and `vas_migration_handler()`; main risks are complex credit/list/migration concurrency and an apparent bad success-path check in `h_allocate_vas_window()` that tests `win->win_addr` before copying `retbuf[1]`.
