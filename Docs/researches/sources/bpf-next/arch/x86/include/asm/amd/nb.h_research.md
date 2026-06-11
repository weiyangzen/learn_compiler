# Research: sources/bpf-next/arch/x86/include/asm/amd/nb.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/amd/nb.h`
- Purpose: declarations for AMD northbridge/GART/L3-cache topology helpers.
- Important symbols/config: `amd_nb_bus_dev_range`, `amd_l3_cache`, `amd_northbridge`, `amd_northbridge_info`, feature flags `AMD_NB_*`, and config-gated helpers such as `amd_nb_num()`, `amd_nb_has_feature()`, `node_to_amd_nb()`, `amd_gart_present()`.
- Dependencies/integration: tied to PCI, AMD node helpers, NUMA, GART flushing, and L3 subcache controls.
- Risks/study notes: `amd_gart_present()` encodes family/model policy inline; stub macros/functions differ between configured and unconfigured builds.
