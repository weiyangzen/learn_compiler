# Research: sources/bpf-next/arch/x86/kernel/cpu/hygon.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/hygon.c`
- Purpose: Hygon vendor CPU setup, including early feature shaping, NUMA node correction, cache/TLB discovery, SVM gating, and vendor-specific mitigations/capabilities.
- Important symbols: `early_init_hygon()`, `bsp_init_hygon()`, `init_hygon()`, `cpu_detect_tlb_hygon()`, and the registered `cpu_dev hygon_cpu_dev`; `srat_detect_node()` and `nearby_node()` implement NUMA fallback heuristics.
- Dependencies/config: uses CPUID/MSR reads, `CONFIG_NUMA`, local APIC/PCI config guards, `resctrl_cpu_detect()`, `init_hygon_cacheinfo()`, and common x86 feature helpers like `set_cpu_cap()` / `clear_cpu_cap()`.
- Integration role: the `cpu_dev_register(hygon_cpu_dev)` hook plugs Hygon into generic x86 CPU identification, so BSP and per-CPU init flow dispatch into these functions.
- Risks/study notes: NUMA repair logic directly touches `__apicid_to_node[]`, so topology assumptions are explicit and fragile; SVM can be removed late via `MSR_VM_CR`; SSBD fallback depends on safe `MSR_AMD64_LS_CFG` access and only enables the alternative path if the MSR is readable.
