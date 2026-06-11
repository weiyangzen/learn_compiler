# Research: sources/bpf-next/kernel/cgroup/rdma.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/cgroup/rdma.c`
- Purpose: RDMA controller providing per-cgroup, per-device limits for RDMA object classes.
- Important symbols/configuration: global `rdmacg_mutex` and `rdmacg_devices`, resource names `hca_handle` and `hca_object`, per-device-per-cgroup pool `struct rdmacg_resource_pool`, exported APIs `rdmacg_try_charge()`, `rdmacg_uncharge()`, `rdmacg_register_device()`, `rdmacg_unregister_device()`, interface files `max/current`, subsystem `rdma_cgrp_subsys`.
- Dependencies: cgroup core, driver-facing `struct rdmacg_device`, seq_file I/O, parser helpers, per-cgroup linked pools, device hotplug serialization via mutex.
- Integration role: RDMA/IB drivers register devices, then charge resources to the current cgroup; userspace can set per-device resource maxima by writing lines like `<dev> hca_handle=... hca_object=...`.
- Risks: all core operations serialize on one mutex; pool lifetime is tied to both device and cgroup lists; failed hierarchical charge must roll back partially charged ancestors; parser is strict and device names must already be registered.
- Study notes: unlike `dmem`, this controller uses integer resource slots rather than page counters and deletes unused pools when all limits are reset to `max` and usage reaches zero.
