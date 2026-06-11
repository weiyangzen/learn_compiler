# Research: sources/bpf-next/arch/x86/kernel/cpu/amd_cache_disable.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/amd_cache_disable.c`
- Purpose: sysfs support for AMD L3 cache index disable and subcache partitioning controls.
- Important symbols/configuration: `amd_calc_l3_indices()`, `amd_get_l3_disable_slot()`, `amd_set_l3_disable_slot()`, `amd_l3_disable_index()`, `subcaches_show/store`, device attrs `cache_disable_0`, `cache_disable_1`, `subcaches`, `cache_get_priv_group()`, `amd_init_l3_cache()`.
- Dependencies: AMD northbridge structures/features (`AMD_NB_L3_INDEX_DISABLE`, `AMD_NB_L3_PARTITIONING`), PCI config space registers around `0x1BC/0x1C4`, cacheinfo sysfs, capability checks, `wbinvd_on_cpu()`.
- Integration role: augments cacheinfo devices with AMD-private L3 control files when supported, using northbridge-backed per-node metadata as `cacheinfo->priv`.
- Risks: writes modify hardware cache behavior directly and require `CAP_SYS_ADMIN`; only two disable slots exist; operations depend on executing `WBINVD` on a CPU sharing the affected node’s L3.
- Study notes: the code is mostly sysfs glue around two hardware concepts: per-subcache masks and per-slot disabled index programming.
