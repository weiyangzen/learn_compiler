# Research: sources/bpf-next/kernel/sched/isolation.c

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

## `sources/bpf-next/kernel/sched/isolation.c`
Purpose: housekeeping CPU management for isolated CPU setups (`nohz_full`, `isolcpus`). It maintains cpumasks for work that must stay off isolated CPUs.

Important symbols/configuration:
- Global state: `struct housekeeping housekeeping`, `housekeeping_overridden` static key.
- Query helpers: `housekeeping_enabled()`, `housekeeping_cpumask()`, `housekeeping_any_cpu()`, `housekeeping_affine()`, `housekeeping_test_cpu()`.
- Dynamic update path: `housekeeping_update(struct cpumask *isol_mask)`.
- Boot parsing: `housekeeping_setup()`, `housekeeping_nohz_full_setup()`, `housekeeping_isolcpus_setup()`.
- Types/flags: `HK_FLAG_DOMAIN_BOOT`, `HK_FLAG_DOMAIN`, `HK_FLAG_MANAGED_IRQ`, `HK_FLAG_KERNEL_NOISE`.

Dependencies:
- Uses RCU-protected cpumask pointers and static branches for low overhead in the common case.
- Integrates with PCI probe workqueues, memcg/vmstat workqueues, timer migration, and kthread housekeeping updates.
- Boot-time allocators: `memblock_alloc_or_panic`, `alloc_bootmem_cpumask_var`.

Integration role:
- Provides the scheduler and other subsystems with a canonical “where background kernel work may run” policy.
- Supports runtime domain updates (`housekeeping_update`) after boot for domain isolation.

Risks:
- Setup logic enforces that at least one present/online CPU remains for housekeeping; misconfiguration is rejected or rewritten to include boot CPU.
- Multiple boot arguments must match on overlapping modes (`nohz_full` vs `isolcpus=domain`) or settings are ignored.
- RCU/cpuset/hotplug locking assumptions are encoded in `housekeeping_dereference_check()`.

Study notes:
- Read boot parser behavior carefully: `isolcpus=nohz` maps to kernel-noise isolation, plain `isolcpus=` defaults to domain isolation.
- `housekeeping_any_cpu()` prefers NUMA-nearest CPU, then distributed online selection, then falls back to current CPU.
