# Research: sources/bpf-next/arch/x86/kernel/cpu/topology.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/topology.c`
- Purpose: early APIC/topology registration, CPU-number assignment, logical-domain queries, and hotplug bookkeeping.
- Important symbols: early per-CPU `x86_cpu_to_apicid` / `x86_cpu_to_acpiid`, `phys_cpu_present_map`, `cpuid_to_apicid[]`, `topology_register_apic()`, `topology_register_boot_apic()`, `topology_get_logical_id()`, `topology_unit_count()`, `topology_init_possible_cpus()`, hotplug helpers.
- Dependencies/integration: consumes APIC IDs from firmware/paravirt enumeration, populates domain bitmaps used by generic topology code, and enforces command-line CPU limits.
- Risks/study notes: real-BSP detection has crash-kernel heuristics and can clamp the system to one CPU; code intentionally fakes a boot APIC when APIC support is absent so higher-level topology queries still work.
