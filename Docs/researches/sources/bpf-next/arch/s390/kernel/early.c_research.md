# Research: sources/bpf-next/arch/s390/kernel/early.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/early.c`
- Early s390 setup path before normal kernel initialization: consumes decompressor-owned boot params, initializes KASAN/storage keys/lowcore/topology/SCLP/arch description, sorts amode31 exception tables, and handles unrecoverable early program checks.
- Key functions are `startup_init()`, `setup_arch_string()`, `setup_topology()`, `setup_lowcore_early()`, and `__do_early_pgm_check()`; dependencies include lowcore, facility/sysinfo/SCLP probes, early console support, and bug/extable handling. Study note: many `early_param()` handlers are intentional no-ops because the decompressor already handled those parameters.
