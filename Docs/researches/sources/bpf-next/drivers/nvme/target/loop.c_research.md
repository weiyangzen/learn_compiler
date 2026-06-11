# Research: sources/bpf-next/drivers/nvme/target/loop.c

Source group: `group-002936-0a7358c354d9`
Grouped report: `Docs/researches/groups/group-002936-0a7358c354d9_research.md`

## `sources/bpf-next/drivers/nvme/target/loop.c`
- Purpose: in-kernel NVMe-oF loop transport connecting host nvme-fabrics core to target `nvmet` without external networking.
- Important symbols/config:
  - Host controller wrapper: `nvme_loop_ctrl`, per-queue `nvme_loop_queue`, request PDU `nvme_loop_iod`.
  - Transport registrations: target-side `nvme_loop_ops`, host-side `nvme_loop_transport`.
  - Queue lifecycle: `nvme_loop_configure_admin_queue`, `nvme_loop_create_io_queues`, `nvme_loop_destroy_*`, reset/shutdown helpers.
  - Request path: `nvme_loop_queue_rq`, `nvme_loop_execute_work`, `nvme_loop_queue_response`.
- Dependencies:
  - Host NVMe fabrics APIs, blk-mq, target request init/completion, shared `nvmet_wq`.
- Integration role:
  - Registers as target transport type `NVMF_TRTYPE_LOOP` and as a host fabrics transport named `"loop"`.
  - Lets host requests become `nvmet_req` objects and target completions become host request completions.
- Risks:
  - Queue/controller reset and teardown sequencing spans both host and target abstractions.
  - Async events are special-cased outside normal request allocation/completion.
  - Port lookup is simple string matching on `traddr`; with no `traddr`, first port wins.
- Study notes:
  - This is the cleanest end-to-end path for understanding host/target integration in one process.
  - Follow `nvme_loop_queue_rq` -> `nvmet_req_init` -> `req.execute` -> `nvme_loop_queue_response` for the main control flow.
