# Research: sources/bpf-next/include/xen/arm/hypervisor.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/arm/hypervisor.h`
Very small ARM Xen runtime header exposing `HYPERVISOR_shared_info`, `xen_start_info`, `xen_early_init`, and no-op CPU hotplug hooks. Its role is architectural linkage for Xen boot/runtime setup; study note: almost all logic is elsewhere, and compile-time stubs under `!CONFIG_XEN` are the important behavior to track.
