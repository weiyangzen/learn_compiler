# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_crat.c

Source group: `group-001369-e7a37aec2839`
Grouped report: `Docs/researches/groups/group-001369-e7a37aec2839_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_crat.c`
Purpose: parses ACPI CRAT tables into KFD topology objects and synthesizes virtual CRATs for CPUs/GPUs when firmware tables are absent or insufficient.

Important symbols/configuration:
- Static cache-description tables (`kaveri_cache_info`, `vega10_cache_info`, `sienna_cichlid_cache_info`, etc.) plus fallback `dummy_cache_info`.
- `kfd_parse_crat_table` and subtype parsers: `kfd_parse_subtype_cu/mem/cache/iolink`.
- `kfd_get_gpu_cache_info` selects cache metadata by `asic_type` or `KFD_GC_VERSION`, sometimes deriving it from `adev->gfx.config`.
- Virtual CRAT generation: `kfd_create_crat_image_virtual`, `kfd_create_vcrat_image_cpu`, `kfd_create_vcrat_image_gpu`.
- GPU topology helpers: `kfd_fill_gpu_direct_io_link_to_cpu`, `kfd_fill_gpu_xgmi_link_to_gpu`, `kfd_fill_gpu_memory_affinity`, `kfd_find_numa_node_in_srat`.

Dependencies:
- ACPI/SRAT/DSDT access, NUMA/cpumask APIs, PCI topology.
- KFD topology objects from `kfd_topology.h`/`kfd_priv.h`.
- AMDGPU hardware descriptors, XGMI bandwidth/hops, gfx config, CU info.

Integration role:
- Converts firmware or synthesized platform data into `kfd_topology_device` lists used elsewhere for node properties, memory heaps, caches, IO links, and debug capability reporting.
- Bridges raw ASIC/gfx configuration into HSA-style cache/memory/link descriptors.
- Supports multi-GPU/XGMI topologies by adding reverse/bidirectional links and large-BAR-aware CPU<->GPU links.

Risks:
- Cache metadata is partly hardcoded per ASIC generation; missing updates fall back to `dummy_cache_info`, which is explicitly temporary.
- `kfd_parse_subtype_cache` assumes compute-unit info has already populated ID bases before cache parsing.
- Virtual GPU CRAT uses fixed `VCRAT_SIZE_FOR_GPU`; overflow is guarded, but new subtype growth could break assumptions.
- Proximity-domain and NUMA association logic mixes ACPI, PCI, and synthetic numbering; incorrect mapping would distort topology exposed to userspace.

Study notes:
- Separate two responsibilities: parsing external CRAT vs building virtual CRAT.
- The most ABI-sensitive structures come from `kfd_crat.h`; this C file mainly fills/parses them.
- `kfd_get_gpu_cache_info` is the key maintenance hotspot when new IP versions land.
