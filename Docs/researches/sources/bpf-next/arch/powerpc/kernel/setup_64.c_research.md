# Research: sources/bpf-next/arch/powerpc/kernel/setup_64.c

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/setup_64.c`
- Purpose: 64-bit early boot core: temporary/real PACA setup, CPU feature discovery, exception configuration, cache-info parsing, per-CPU area setup, stack allocation under bolted/RMO constraints, SMT enable policy, and secondary CPU release.
- Important symbols: `early_setup()` is the 64-bit entrypoint before normal `setup_arch()`; `configure_exceptions()` handles AIL/endian/SCV constraints; `cpu_ready_for_interrupts()` finalizes LPCR/HFSCR/PACA MSR state; `initialize_cache_info()` parses cache nodes; `ppc64_bolted_size()` defines no-fault linear-mapping limits; `setup_per_cpu_areas()` initializes percpu first chunks.
- Dependencies: PACA, hypervisor/OPAL/pseries hooks, DT CPU features, MMU mode, feature fixups, kdump, percpu allocator, and firmware feature detection.
- Integration role: this file provides most of the 64-bit architectural substrate that common setup later builds on.
- Risks: many operations occur before full virtual memory and generic infrastructure are available; emergency/machine-check stacks must satisfy real-mode and sub-4G constraints on some platforms; SCV support is dynamically suppressed in some KVM/pseries/hash combinations.
- Study notes: the most important conceptual split is between `early_setup()`/`early_setup_secondary()` and later `setup_arch()`; 64-bit boot is PACA- and firmware-mode-driven in ways not present on 32-bit.
