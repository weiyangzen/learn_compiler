# Research: sources/bpf-next/arch/powerpc/platforms/pseries/lpar.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/lpar.c`
- Purpose: core pSeries LPAR support: VPA/DTL registration, dispatch-statistics plumbing, HPT/radix process-table registration, hash MMU hypervisor operations, HPT resize, CMO page hinting, and hcall tracing helpers.
- Important symbols/config: `alloc_dtl_buffers()`, `register_dtl_buffer()`, `vpa_init()`, `hpte_init_pseries()`, `radix_init_pseries()`, `pseries_lpar_register_process_table()`, `pseries_lpar_resize_hpt()`, `pseries_lpar_read_hblkrm_characteristics()`, `h_get_mpp()`, `h_get_mpp_x()`. Major feature fences: `CONFIG_PPC_SPLPAR`, `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_PPC_RADIX_MMU`, `CONFIG_PPC_SMLPAR`, `CONFIG_TRACEPOINTS`.
- Dependencies: hypervisor calls (`plpar_*`, `H_*` opcodes), lppaca/paca per-CPU structures, procfs/debugfs, CPU hotplug, stop_machine, PAPR sysparm, VPHN associativity, MMU hash/radix infrastructure.
- Integration role: wires platform MMU ops for hashed LPAR, exposes VPA/dispatch telemetry, provides resize/flush/invalidate implementations, and exports memory entitlement hcalls used elsewhere.
- Risks: many concurrency-sensitive paths rely on per-CPU buffers, `dtl_access_lock`, hotplug state, and hypervisor return-code conventions; HPT invalidation and resize code is correctness-critical and architecture-specific; `BUG_ON()` is used in several low-level MMU paths.
- Study notes: `H_BLOCK_REMOVE` support is discovered dynamically into `hblkrm_size[][]`; dispatch stats are opt-in via procfs and create delayed workers per CPU; `arch_free_page()` only hints unused pages when hash MMU + CMO support are active.
