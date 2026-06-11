# Research: sources/bpf-next/drivers/nvme/target/rdma.c

Source group: `group-002937-f11b9e3bde35`
Grouped report: `Docs/researches/groups/group-002937-f11b9e3bde35_research.md`

## `sources/bpf-next/drivers/nvme/target/rdma.c`
- Purpose: implements the NVMe-oF RDMA target transport, handling connection management, queue/QP setup, RDMA data movement, inline data, optional SRQ use, and PI-aware RDMA read/write paths.
- Important symbols/configuration: module params `use_srq` and `srq_size`; `struct nvmet_rdma_queue`, `nvmet_rdma_device`, `nvmet_rdma_cmd`, `nvmet_rdma_rsp`; `nvmet_rdma_ops` advertises keyed SGL and metadata support; command flow centers on `nvmet_rdma_recv_done`, `nvmet_rdma_handle_command`, `nvmet_rdma_map_sgl`, `nvmet_rdma_execute_command`, and completion callbacks for SEND/RDMA READ/RDMA WRITE.
- Dependencies: RDMA CM, IB verbs, `rdma_rw` helpers, NVMe RDMA CM protocol structs, optional T10 PI/integrity support, and core target helpers from `nvmet.h`.
- Integration role: registers transport type `NVMF_TRTYPE_RDMA`, exposes add/remove port logic, creates target queues on RDMA connection requests, and translates keyed/inline SGLs into `nvmet_req` buffers plus RDMA READ/WRITE work requests.
- Risks: many moving parts are asynchronous: CM events, CQ completions, response tag allocation, SRQ vs per-queue receives, and queue disconnect. WR credit management via `sq_wr_avail` is critical; exhaustion pushes responses into a wait list. PI handling mutates command control bits and transfer lengths, so subtle metadata bugs are possible. Device-removal paths are also nontrivial.
- Study notes: useful path is `nvmet_rdma_cm_handler` -> `queue_connect` -> `alloc_queue/create_queue_ib`; per-command path is RECV completion -> `nvmet_req_init` -> SGL mapping -> optional RDMA READ -> execute -> optional RDMA WRITE/SEND. The transport specifically supports keyed SGLs and invalidation, unlike TCP.
