# Research: sources/bpf-next/drivers/nvme/target/fc.c

Source group: `group-002936-0a7358c354d9`
Grouped report: `Docs/researches/groups/group-002936-0a7358c354d9_research.md`

## `sources/bpf-next/drivers/nvme/target/fc.c`
- Purpose: full Fibre Channel transport for NVMe target, including LS exchange handling, association/queue management, and FCP data/response movement.
- Important symbols/config:
  - Major objects: `nvmet_fc_tgtport`, `nvmet_fc_tgt_assoc`, `nvmet_fc_tgt_queue`, `nvmet_fc_fcp_iod`, `nvmet_fc_ls_iod`.
  - Transport entrypoints exported to LLDDs: `nvmet_fc_register_targetport`, `nvmet_fc_unregister_targetport`, `nvmet_fc_rcv_ls_req`, `nvmet_fc_rcv_fcp_req`, `nvmet_fc_rcv_fcp_abort`, `nvmet_fc_invalidate_host`.
  - Transport ops registered with nvmet: `nvmet_fc_tgt_fcp_ops`.
  - DMA wrappers allow operation with NULL `dev` (notably for loopback-style users).
- Dependencies:
  - `linux/nvme-fc-driver.h`, `linux/nvme-fc.h`, host FC definitions from `../host/fc.h`, target core APIs, workqueues, RCU, IDA.
- Integration role:
  - Registers as `NVMF_TRTYPE_FC` transport.
  - Maps FC association/connection concepts onto `nvmet_ctrl`, `nvmet_sq`, and `nvmet_cq`.
  - Owns FC-specific queueing, deferred request handling, LS request/response formatting, and discovery change signaling.
- Risks:
  - This is the most concurrency-heavy file in the subset: RCU lists, refcounts, multiple workqueues, transport callbacks, and abort races.
  - Deferred FCP request handling (`-EOVERFLOW` path) is intricate and tightly coupled to LLDD contract.
  - Association teardown deliberately overlaps with outstanding I/O/LS cleanup and host invalidation.
- Study notes:
  - Separate it mentally into four layers: target-port registration, LS control path, association/queue lifetime, FCP data path.
  - The `nvmet_fc_fcp_iod` state machine around `WRITEDATA` / `READDATA` / `RSP` is the core transport execution logic.
