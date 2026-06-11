# Research: sources/bpf-next/drivers/infiniband/sw/rdmavt/mmap.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mmap.h`
Purpose: declarations for the generic `rdmavt` mmap support.

Important symbols: init, release, mmap, create, and update helpers.

Dependencies/integration: tied to `struct rvt_mmap_info` and `struct rvt_dev_info` from `rdma_vt.h`.

Risks/study notes: no standalone logic; it exposes the user-mapping control plane used by several object types.
