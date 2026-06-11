# Research: sources/bpf-next/arch/x86/kernel/amd_nb.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/amd_nb.c`
- Purpose: shared discovery/cache layer for AMD/Hygon northbridge metadata, GART flush control, and a few family-specific L3/erratum helpers.
- Important symbols/config: `amd_nb_num()`, `amd_nb_has_feature()`, `node_to_amd_nb()`, `amd_get_mmconfig_range()`, `amd_get_subcaches()`, `amd_set_subcaches()`, `amd_flush_garts()`.
- Dependencies: AMD node PCI helpers (`amd_node_get_func()`), CPUID/family checks, PCI config space, per-node misc/link devices.
- Integration role: foundational service layer used by GART/IOMMU and other AMD-specific code to find per-node PCI functions and feature flags.
- Risks: initialization assumes every node has a function-3 misc device; feature enablement is family/model-gated; GART flushing uses cached config values and serialized polling, so broken enumeration disables downstream functionality.
- Study notes: `amd_cache_northbridges()` builds the per-node table; `amd_cache_gart()` then enables the `AMD_NB_GART` feature only if flush bookkeeping succeeds.
