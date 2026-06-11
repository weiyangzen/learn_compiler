# Research: sources/bpf-next/arch/mips/kernel/smp.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/smp.c`
- Purpose: architecture-generic MIPS SMP core: CPU maps, sibling/core masks, IPI allocation/sending, secondary CPU startup synchronization, TLB shootdowns, and broadcast timer helpers.
- Important symbols: `__cpu_number_map`, `__cpu_logical_map`, `cpu_sibling_map`, `cpu_core_map`, `cpu_foreign_map`, `register_smp_ops()`, `start_secondary()`, `smp_prepare_cpus()`, `__cpu_up()`, `flush_tlb_*()` family, `mips_smp_ipi_allocate()/free()`, and global `mp_ops`.
- Configuration behavior: `CONFIG_GENERIC_IRQ_IPI` adds domain-based IPI allocation and per-CPU handlers; `CONFIG_HOTPLUG_PARALLEL` changes bring-up synchronization; `CONFIG_HOTPLUG_CORE_SYNC_DEAD` and `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST` add cleanup/broadcast helpers.
- Dependencies/integration: central bridge between Linux generic SMP/cpuhotplug code and platform backends (`plat_smp_ops` from BMIPS/CPS/MT/UP); TLB invalidation paths integrate with MMID/ginv support, htw control, and local flush primitives.
- Risks: correctness depends on coherent maintenance of sibling/core/foreign masks during hotplug; TLB shootdown logic branches on MMID, `mm_users`, and executable mappings; IPI domain discovery has partial-DT fallback and will `BUG()` on inconsistent SMP setups.
- Study notes: this is the architectural control plane; platform files mostly provide boot/IPI mechanics beneath this API.
