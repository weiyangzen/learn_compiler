# Research: sources/bpf-next/arch/sparc/kernel/smp_64.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/smp_64.c`
- Purpose: 64-bit SPARC SMP implementation covering CPU bring-up, xcalls/IPIs, tick synchronization, cache/TLB shootdowns, hotplug, and percpu-area setup.
- Important symbols: topology masks (`cpu_sibling_map`, `cpu_core_map`, `cpu_core_sib_map`, `cpu_core_sib_cache_map`), `xcall_deliver()`, `smp_boot_one_cpu()`, `smp_synchronize_one_tick()`, `hypervisor_xcall_deliver()`, `smp_flush_tlb_*()`, `arch_smp_send_reschedule()`, `setup_per_cpu_areas()`.
- Dependencies: trap-block metadata, hypervisor/PROM CPU start APIs, `tick_ops`, TLB/cache helpers, CPU hotplug framework, and sun4u/sun4v-specific interrupt mechanisms.
- Integration role: central cross-CPU transport for function calls, scheduler IPIs, TLB/cache invalidation, KGDB capture, and stop/poke paths; `smp_setup_processor_id()` selects the xcall transport by `tlb_type`.
- Risks/study: retry/timeout logic in `spitfire`, `cheetah`, and `sun4v` mondo delivery is delicate; hotplug mutates sibling/core maps; the visible snippet contains `unsigned long pfn = folio_pfn(folio)` without a semicolon, which would be a compile-time issue if this is the exact source.
