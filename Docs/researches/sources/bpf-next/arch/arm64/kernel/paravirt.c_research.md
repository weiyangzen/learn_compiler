# Research: sources/bpf-next/arch/arm64/kernel/paravirt.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/paravirt.c`
Purpose: arm64 paravirtual stolen-time support using SMCCC hypervisor interfaces. Important symbols are per-CPU `stolen_time_region`, `para_steal_clock()`, CPU hotplug callbacks `stolen_time_cpu_online()/stolen_time_cpu_down_prepare()`, feature probe `has_pv_steal_clock()`, and init `pv_time_init()`. Dependencies include SMCCC calls, memremap/memunmap, RCU-protected per-CPU pointers, static calls, and scheduler stolen-time static keys. Integration role: it plugs hypervisor-provided stolen-time accounting into generic scheduler accounting with dynamic enablement. Risks are early calls before per-CPU mapping is installed, validation of mapped structure revision/attributes, and cleanup ordering on CPU offline. Study notes: the runtime fast path is just `para_steal_clock()`; everything else is setup and capability plumbing.
