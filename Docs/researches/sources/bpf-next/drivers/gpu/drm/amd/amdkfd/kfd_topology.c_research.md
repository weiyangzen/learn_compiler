# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_topology.c

Source group: `group-001373-00f96d5ec406`
Grouped report: `Docs/researches/groups/group-001373-00f96d5ec406_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_topology.c`
Purpose: builds and maintains the KFD topology model and sysfs view for CPU/GPU nodes, memory/cache/io-link/p2p-link/perf properties, GPU add/remove events, and capability reporting.

Important symbols/configuration:
- Global state: `topology_device_list`, `sys_props`, `topology_lock`, `topology_crat_proximity_domain`.
- Device lookup helpers by proximity domain, GPU ID, or enumeration index.
- Sysfs show/build/remove code for system properties, nodes, memory banks, caches, io-links, p2p-links, and perf groups.
- Initialization path: `kfd_topology_init` creates/parses a CPU VCRAT, updates sysfs, and patches additional non-CRAT info.
- GPU hot-add path: `kfd_topology_add_device[_locked]`, `kfd_generate_gpu_id`, `kfd_assign_gpu`, cache/iolink/p2p filling, capability population.
- GPU remove/update path: `kfd_topology_remove_device`, `kfd_topology_update_io_links`, `kfd_update_svm_support_properties`.
- Helpers for link flags (`no atomics`, `non coherent`), recommended SDMA engines, indirect/p2p link creation, NUMA/APIC conversion, debugfs iteration.

Dependencies:
- Linux sysfs/kobject APIs, DMI, PCI/PCIe capability queries, cpufreq, CRC16, rwsems, lists.
- CRAT/VCRAT generation/parsing helpers, device cgroup permission checks, queue/debug helpers, AMDGPU cache/memory/XGMI/RAS data.
- Includes `kfd_svm.h` to expose SVM capability in topology properties.

Integration role:
- Presents the public HSA topology view for KFD userspace and mirrors runtime GPU availability/removal.
- Encodes key feature visibility such as render node minor, engine counts, cache shapes, coherency, atomics, and SVM support.

Risks:
- Sysfs construction is allocation-heavy and stateful; partial failures can leave complex teardown paths.
- Global mutable topology with proximity-domain renumbering on removal means consumers must treat IDs as dynamic.
- `kfd_update_svm_support_properties` only rebuilds sysfs on enable path in the visible code; disable path clears the bit in memory but does not visibly refresh sysfs.
- Multiple capability bits are patched after CRAT parsing; correctness depends on these fixups staying aligned with evolving hardware rules.

Study notes:
- Read in three passes: global list/sysfs plumbing, GPU add/remove mechanics, then per-feature property patching.
- The code distinguishes direct `io_links` from indirect/peer `p2p_links`; that matters for topology interpretation and SDMA recommendations.
