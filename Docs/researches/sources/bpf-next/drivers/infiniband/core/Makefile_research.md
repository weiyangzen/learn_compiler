# Research: sources/bpf-next/drivers/infiniband/core/Makefile

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/infiniband/core/Makefile`
- **Purpose:** Build graph for the RDMA/InfiniBand core and optional userspace/control-plane pieces.
- **Key symbols/config:** `ib_core-y` aggregates core objects; `ib_cm-y`, `iw_cm-y`, `rdma_cm-y`, `rdma_ucm-y`, `ib_umad-y`, `ib_uverbs-y` split protocol/user ABI pieces; config gates add `security.o`, `cgroup.o`, `umem*`.
- **Dependencies:** `CONFIG_INFINIBAND_*`, `CONFIG_SECURITY_INFINIBAND`, `CONFIG_CGROUP_RDMA`, user-memory and ODP options.
- **Integration role:** Produces `ib_core.o`, `ib_cm.o`, `iw_cm.o`, `rdma_cm.o`, `ib_umad.o`, and `ib_uverbs.o` from shared object lists.
- **Risks / study notes:** Many user-visible ABIs are composed here via object lists, so config deltas can materially change exported RDMA userspace behavior. `CFLAGS_cma_trace.o += -I$(src)` is a small but important trace-build customization.
