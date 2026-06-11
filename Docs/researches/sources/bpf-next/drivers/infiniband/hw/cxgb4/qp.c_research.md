# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/qp.c

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/qp.c`
- Purpose: queue pair and shared receive queue implementation for cxgb4: queue allocation, firmware resource programming, WQE construction, send/recv posting, QP state machine, termination/flush handling, and SRQ create/destroy paths.
- Key symbols/configuration: module params `db_delay_usecs`, `ocqp_support`, `db_fc_threshold`, `db_coalescing_threshold`, `max_fr_immd`; resource helpers `alloc_ird()`/`free_ird()`; queue builders such as `create_qp()`, `build_rdma_send/write/read/memreg`, `post_write_cmpl()`; verbs entry points `c4iw_post_send()`, `c4iw_post_receive()`, `c4iw_create_qp()`, `c4iw_modify_qp()`, `c4iw_destroy_qp()`, SRQ functions.
- Dependencies/integration: tightly coupled to `t4.h` queue layout/doorbells, `t4fw_ri_api.h` firmware WR formats, resource allocators in `resource.c`, endpoint/EP disconnect logic, and RDMA core verbs objects exposed via `provider.c`.
- Risks/study notes: much of the logic depends on wrap-aware writes into ring buffers and exact `len16` sizing; user QPs require BAR2 mappings and fail if queue IDs are outside BAR2 range; the NVMe-oF-style write-completion fast path is feature- and shape-gated; state changes mix mutex, spinlock, waitqueue, CQ callbacks, and EP refcounting, so teardown/error transitions are the hardest path to reason about.
