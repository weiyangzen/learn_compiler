# Research: sources/bpf-next/drivers/nvme/target/core.c

Source group: `group-002936-0a7358c354d9`
Grouped report: `Docs/researches/groups/group-002936-0a7358c354d9_research.md`

## `sources/bpf-next/drivers/nvme/target/core.c`
- Purpose: central NVMe target framework. It owns global workqueues/caches, transport registration, controller/subsystem/namespace lifecycle, request parsing/completion, async events, keep-alive, and module init/exit.
- Important symbols/config:
  - Globals: `nvmet_wq`, `nvmet_aen_wq`, `buffered_io_wq`, `zbd_wq`, `nvmet_bvec_cache`, `nvmet_transports[]`, `cntlid_ida`.
  - Synchronization: `nvmet_config_sem` protects discovery-relevant config; `nvmet_ana_sem` protects ANA state/counters; per-subsystem `mutex`, per-controller `mutex` and `error_lock`, request/queue `percpu_ref`.
  - Core request path: `nvmet_req_init`, `nvmet_parse_io_cmd`, `nvmet_req_complete`, `nvmet_req_alloc_sgls`, `nvmet_check_transfer_len`.
  - Object lifecycle: `nvmet_ns_alloc/enable/disable/free`, `nvmet_alloc_ctrl`, `nvmet_ctrl_put`, `nvmet_subsys_alloc/put`.
- Dependencies:
  - Linux block/file/DMA primitives, workqueues, xarray, radix tree, RCU, IDA, PCI P2PDMA, debugfs, tracepoints.
  - Calls into other target backends/transports via `nvmet_*` helpers from `nvmet.h` and transport ops in `struct nvmet_fabrics_ops`.
- Integration role:
  - Dispatches fabrics/admin/I/O commands to backend-specific parsers.
  - Bridges subsystem namespace state to discovery/AEN behavior.
  - Provides the exported transport API used by FC/loop and likely other transports outside this prompt.
- Risks:
  - Heavy lifecycle/concurrency surface: lock ordering between config semaphores, subsystem mutexes, RCU, workqueues, and `percpu_ref` shutdown is critical.
  - Namespace disable path depends on removing lookup visibility before draining refs; subtle misuse elsewhere would UAF.
  - Port enable logic trusts transports to fill `inline_data_size`, `max_queue_size`, `mdts`; invalid transport behavior is only partially clamped.
  - P2P memory support adds extra device/refcount complexity and transport-device coupling.
- Study notes:
  - Read this file as the state-machine backbone: request parse -> backend execute -> completion.
  - The AEN, keep-alive, and controller creation/destruction flows are the main cross-file coordination points.
  - `nvmet_find_get_subsys`, `nvmet_host_allowed`, and transport registration are key for connect/discovery behavior.
