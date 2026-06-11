# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/provider.c

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/provider.c`
- Purpose: RDMA provider glue for Chelsio cxgb4 iWARP; owns `ib_device_ops` registration, user context lifecycle, PD allocation, mmap exposure, port/device query paths, sysfs attributes, and device register/unregister.
- Key symbols/configuration: module param `fastreg_support`; ucontext handlers `c4iw_alloc_ucontext()`/`c4iw_dealloc_ucontext()`; mmap dispatcher `c4iw_mmap()` with `CXGB4_MMAP_*`; stats/sysfs helpers; `c4iw_dev_ops`; `c4iw_register_device()`.
- Dependencies/integration: depends on RDMA core verbs/iw_cm APIs, Chelsio low-level device fields in `rdev.lldi`, mmap bookkeeping helpers from `iw_cxgb4.h`, and queue/stat limits from `t4.h`.
- Risks/study notes: ABI compatibility is explicit in the downlevel `libcxgb4` branch; `c4iw_alloc_ucontext()` toggles `T4_STATUS_PAGE_DISABLED` on the shared device when old userspace is detected; `c4iw_mmap()` is one-shot because it removes the saved mapping before remap; `query_gid` synthesizes GID from Ethernet MAC, so this file is firmly Ethernet/iWARP-facing rather than InfiniBand-native.
