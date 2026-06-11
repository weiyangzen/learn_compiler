# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_topology.h

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_topology.h`
Purpose: declares the topology data structures shared across amdkfd and the optional SVM capability update API.

Important symbols/configuration:
- `struct kfd_node_properties` is the main exported node descriptor: counts, clocks, IDs, capability bits, debug properties, engine/queue sizing, and public name.
- `struct kfd_mem_properties`, `kfd_cache_properties`, `kfd_iolink_properties`, `kfd_perf_properties` mirror sysfs-exposed sub-objects.
- `struct kfd_topology_device` packages one topology node plus lists of all sub-properties and sysfs/kobject handles.
- `struct kfd_system_properties` stores global topology metadata and root kobjects.
- `CACHE_SIBLINGMAP_SIZE` and watchpoint mask constants shape cache/debug encoding.
- `kfd_update_svm_support_properties` is conditionally declared/stubbed under `CONFIG_HSA_AMD`.

Dependencies:
- Linux DMI/types/list/sysfs headers plus `kfd_crat.h`.
- Uses `struct kfd_node`, `struct amdgpu_device`, and kobject/sysfs types.

Integration role:
- Defines the ABI-facing in-kernel representation from which `kfd_topology.c` builds sysfs.
- Provides the structural contract for CRAT parsing and topology population code.

Risks:
- Many fields are user-visible through sysfs, so layout/semantics drift can create compatibility issues even without a formal C ABI.
- Fixed-size arrays like `name[32]` and `sibling_map[128]` rely on producers staying within bounds.

Study notes:
- This header is the compact schema for the topology subsystem; pair it with the `*_show` functions in `kfd_topology.c` to see which fields are exposed.
