# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_provider.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_provider.c`
- Purpose: RDMA verbs provider glue for `mthca`: device/port queries, ucontext setup, PD/AH/CQ/QP/SRQ/MR verbs, sysfs attributes, and device registration.
- Important symbols: `mthca_query_device/port/pkey/gid`, `mthca_alloc_ucontext`, `mthca_alloc_pd`, `mthca_create_qp/cq/srq`, `mthca_reg_user_mr`, `mthca_resize_cq`, `mthca_init_node_data`, and the layered `ib_device_ops` tables (`mthca_dev_ops`, Arbel/Tavor SRQ ops, Arbel/Tavor post/notify ops).
- Dependencies: extensive RDMA core APIs, MAD firmware interface (`mthca_MAD_IFC`), internal allocators for UAR/PD/QP/CQ/SRQ/MR, memfree user DB mapping, and uverbs ABI structs from `rdma/mthca-abi.h`.
- Integration role: this is the public kernel-facing binding that exposes all lower-level `mthca_*` subsystems to `ib_core`.
- Risks: many user-object paths perform multi-step resource setup with rollback; failures after DB mappings or udata copies must stay perfectly paired. Some compatibility behavior (`reg_mr_warned` if old userspace omits attrs) preserves old ABI but weakens strict validation.
- Study notes: device ops are composed incrementally with `ib_set_device_ops`, allowing a base set plus hardware-mode-specific overrides.
