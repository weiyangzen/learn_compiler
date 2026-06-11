# Research: sources/bpf-next/arch/alpha/kernel/setup.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/setup.c`
- Alpha early-boot and platform selection code: initializes `hwrpb`, parses boot args, selects `alpha_mv`, discovers memory, reserves kernel/initrd ranges, sets caches, default console/root device, and enters SMP/paging setup.
- Key symbols: exported globals `hwrpb`, `alpha_mv`, `__direct_map_base/__size`, `alpha_using_srm`, `boot_cpuid`; boot tunables `mem_size_limit`, `alpha_agpgart_size`, `srmcons_output`, `alpha_verbose_mcheck`; machine-vector selectors `get_sysvec`, `get_sysvec_byname`, `get_sysnames`.
- Dependencies/integration: consumes Alpha firmware data structures (`HWRPB`, memdesc, percpu structs), SRM callback console helpers, memblock, PCI hose list, sysrq/panic notifiers, and per-platform `alpha_machine_vector` implementations defined in the `sys_*.c` files.
- Risks/study notes: system identification is table-driven and partly heuristic (`ssn` string checks for `MILO`/`QEMU`); memory is forcibly capped at 32 GiB unless overridden or discontig memory is used; cache sizing uses probing and hardcoded CPU-family assumptions; `/proc/cpuinfo` ABI depends on exact frame/layout strings and cache-shape encoding.
