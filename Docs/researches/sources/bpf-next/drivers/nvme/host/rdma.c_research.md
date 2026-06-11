# Research: sources/bpf-next/drivers/nvme/host/rdma.c

Source group: `group-002934-527e96c243ac`
Grouped report: `Docs/researches/groups/group-002934-527e96c243ac_research.md`

## `sources/bpf-next/drivers/nvme/host/rdma.c`
- Purpose: NVMe-oF RDMA host transport, covering RDMA CM connection management, queue/QP/CQ setup, request DMA/MR handling, completion processing, reconnect/error recovery, and transport registration.
- Important symbols/configuration: `struct nvme_rdma_ctrl`, `nvme_rdma_queue`, `nvme_rdma_request`, and `nvme_rdma_device` hold controller, queue, per-request, and shared RDMA-device state; module param `register_always` chooses between always registering memory or using the unsafe global rkey fast path for simple mappings.
- Connection/queue lifecycle: `nvme_rdma_alloc_queue` creates an `rdma_cm_id` and resolves address/route; `nvme_rdma_cm_handler` drives address-resolved, route-resolved, established, rejection, and disconnect events; `nvme_rdma_create_queue_ib` allocates CQ/QP/response ring and MR pools; setup is split between admin and I/O queue configuration.
- Request/data path: `nvme_rdma_queue_rq` maps the command capsule, calls `nvme_setup_cmd`, maps payloads via SG inline, single unsafe rkey, fast registration MR, or integrity MR (`nvme_rdma_map_sg_*`), then posts SEND work requests; completion is two-sided, with `nvme_rdma_send_done` and `nvme_rdma_recv_done` meeting via `refcount_t ref`.
- Integrity/protection info: if T10 PI is enabled, the transport can register integrity-aware MRs, populate `ib_sig_attrs`, and translate PI check failures into NVMe status in `nvme_rdma_check_pi_status`.
- Dependencies/integration role: depends on RDMA CM, IB verbs/MR pools, block-mq, NVMe fabrics core, and integrity support; integration points are `nvme_rdma_ctrl_ops`, `nvmf_transport_ops nvme_rdma_transport`, and the `ib_client` used to tear down controllers on RDMA device removal.
- Risks: subtle lifetime rules span CM IDs, QPs, MR pools, DMA mappings, and dual completion paths; using `IB_PD_UNSAFE_GLOBAL_RKEY` is explicitly called out as unsafe; reconnect/error recovery must coordinate controller state transitions with queue teardown to avoid hanging blk-mq requests.
- Study notes: follow `nvme_rdma_create_ctrl` → `nvme_rdma_setup_ctrl` for bring-up, then `nvme_rdma_queue_rq` → `nvme_rdma_post_send` → `nvme_rdma_recv_done` for the hot path, and `nvme_rdma_error_recovery_work` / `nvme_rdma_reconnect_ctrl_work` for fault handling.
