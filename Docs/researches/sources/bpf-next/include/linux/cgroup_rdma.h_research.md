# Research: sources/bpf-next/include/linux/cgroup_rdma.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/cgroup_rdma.h`
Purpose: RDMA-specific cgroup controller interface for device registration and per-resource charge/uncharge. Important symbols are `enum rdmacg_resource_type`, `struct rdma_cgroup`, `struct rdmacg_device`, and the register/charge APIs; integration is with RDMA/IB stacks under `CONFIG_CGROUP_RDMA`, and disabled builds expose no stubs except type/enum visibility, so callers must be config-aware.
