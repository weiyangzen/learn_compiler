# Research: sources/bpf-next/arch/mips/include/asm/cpu-info.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/cpu-info.h`
- Purpose: defines the per-CPU capability/state record `struct cpuinfo_mips`, including caches, TLB geometry, ISA/ASE/option bits, guest/VZ metadata, watch registers, VM bits, and probe-derived masks.
- Important symbols/config: `struct cache_desc`, `struct guest_info`, cache flag bits, `cpu_data[]` plus `current_cpu_data/raw_current_cpu_data/boot_cpu_data`, notifier helpers for `/proc/cpuinfo`, inline topology helpers `cpu_cluster/cpu_core/cpu_vpe_id`, ASID helpers, sibling test `cpus_are_siblings`.
- Dependencies/integration/risk: depends on `asm/mipsregs.h`, `linux/cache.h`, SMP helpers, and CP0 global-number bit definitions. Integration is foundational: `cpu_probe()` fills this structure and most other headers read it indirectly. Risk areas are config-dependent layout fields (`CONFIG_MIPS_ASID_BITS_VARIABLE`, Loongson CPUCFG emulation) and assumptions about package/globalnumber encoding.
