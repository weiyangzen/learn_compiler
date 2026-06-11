# Research: sources/bpf-next/arch/x86/kernel/cpu/cacheinfo.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/cacheinfo.c`
- Purpose: enumerates cache hierarchy and shared-cache topology, fills `cacheinfo` leaves, builds shared CPU masks, and manages cache/MTRR/PAT reinitialization across boot and hotplug.
- Important symbols: per-CPU `cpu_llc_shared_map` and `cpu_l2c_shared_map`, `memory_caching_control`, `_cpuid4_info` and related CPUID leaf unions, and `cpu_cacheinfo_mask` for stop-machine coordination.
- Enumeration paths: Intel prefers CPUID leaf `0x4` with fallback to descriptor table leaf `0x2`; AMD/Hygon use `0x8000001d` when `TOPOEXT` exists and otherwise emulate CPUID4 from legacy leaves `0x80000005/06`.
- Topology logic: helpers like `get_cache_id()`, `calc_cache_topo_id()`, `cacheinfo_amd_init_llc_id()`, and `__cache_cpumap_setup()` derive LLC/L2 sharing domains from APIC IDs and leaf-sharing counts.
- Integration role: `init_*_cacheinfo()` seeds `cpu_cacheinfo->num_leaves`, `populate_cache_leaves()` fills each `struct cacheinfo`, and shared maps tie into generic `linux/cacheinfo.h` consumers. `common.c` vendor init calls into these routines.
- Cache control path: `cache_disable()` / `cache_enable()` serialize local cache-off transitions for MTRR/PAT programming, with `cache_bp_init()`, `cache_ap_online()`, and `cache_aps_init()` coordinating boot CPU, APs, suspend/resume, and CPU hotplug.
- Dependencies: CPUID helpers, topology helpers, MTRR/PAT code, stop-machine, cpuhotplug, TLB flush accounting, and optional AMD northbridge L3 metadata via `amd_init_l3_cache()`.
- Risks: shared-mask setup mixes vendor-specific and generic heuristics, so wrong CPUID sharing data can misclassify cache domains. Cache-disable logic is intentionally local-CPU only and comments admit it is not globally ideal during MTRR changes.
- Study notes: separate the file mentally into two halves: cache discovery/topology and cache-control reinitialization. The AMD legacy emulation path is the most architecture-specific portion.
