# Research: sources/bpf-next/drivers/infiniband/core/cgroup.c

Source group: `group-001964-de7cd614207c`
Grouped report: `Docs/researches/groups/group-001964-de7cd614207c_research.md`

## `sources/bpf-next/drivers/infiniband/core/cgroup.c`
- `Purpose:` Thin RDMA-cgroup bridge for registering devices and charging/uncharging RDMA resources.
- `Important symbols/configuration:` `ib_device_register_rdmacg()` sets `device->cg_device.name` and registers it. `ib_rdmacg_try_charge()` and `ib_rdmacg_uncharge()` wrap `rdmacg_try_charge()` / `rdmacg_uncharge()` for `struct ib_rdmacg_object`.
- `Dependencies:` `core_priv.h` for device definitions and the RDMA cgroup API exposed elsewhere.
- `Integration role:` Called during device lifetime and resource allocation paths so user-space RDMA usage participates in cgroup accounting.
- `Risks and study notes:` This file contains almost no policy; correctness depends on callers invoking register/unregister at the right points relative to user visibility and resource teardown, as noted in the function comments.
