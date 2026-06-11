# Research: sources/bpf-next/arch/powerpc/platforms/pseries/hotplug-memory.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/hotplug-memory.c`
- Purpose: pSeries memory DLPAR support around DRMEM/LMB metadata, associativity updates, online/offline/remove/add flows, and OF reconfiguration tracking.
- Important symbols/config: `update_lmb_associativity_index()` may extend `/ibm,dynamic-reconfiguration-memory`’s `ibm,associativity-lookup-arrays`; `dlpar_add_lmb()` and `dlpar_remove_lmb()` are the core per-LMB operations. Public dispatcher `dlpar_memory()` supports add/remove by count, index, or indexed-count.
- Dependencies/integration: uses DRMEM iterators/flags, generic memory hotplug (`__add_memory`, `__remove_memory`, `device_online/offline`), memblock bookkeeping, FADUMP checks, and OF reconfig notifiers.
- Risks/study notes: code carefully stages DRC acquisition/release and reservation markers to rollback multi-LMB operations. Remove support is compiled out without `CONFIG_MEMORY_HOTREMOVE`. OF property cloning/updating is manual and sensitive to property layout assumptions.
