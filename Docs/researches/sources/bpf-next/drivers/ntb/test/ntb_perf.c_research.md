# Research: sources/bpf-next/drivers/ntb/test/ntb_perf.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/test/ntb_perf.c`
- **Purpose:** Performance measurement client that negotiates inbound/outbound NTB buffers with peers, then copies large test payloads through MWs using CPU or DMA and exposes results through debugfs.
- **Important symbols/config:** Module params `chunk_order`, `total_order`, `use_dma`, and `max_mw_size` shape workload and resource sizing. `struct perf_ctx` holds peer service state plus worker threads. `struct perf_peer` tracks negotiated inbound/outbound buffer translations. `enum perf_cmd` defines a tiny control protocol over messages or scratchpads.
- **Dependencies:** Uses NTB link/db/msg/spad/MW APIs, DMAEngine for optional copy, workqueues/completions/waitqueues, and debugfs. It can choose message registers first, then fall back to scratchpad+doorbell command transport in `perf_init_service()`.
- **Integration role:** Exercises both control-plane and data-plane NTB features. Peer setup is a handshake: exchange sizes, allocate inbound buffers, publish translations, map peer outbound windows, then run worker threads against the established mappings.
- **Risks:** DMA path maps outbound MMIO resources for DMA and assumes alignment from `is_dma_copy_aligned()`. Termination and cleanup are race-prone because test workers, service work, and link transitions all mutate peer state; `perf_terminate_test()` relies on `cancel_work_sync()` and wakeups to unwind. Scratchpad/message protocol has retry loops but minimal sequencing beyond “command slot must be free”.
- **Study notes:** Read control protocol first: `perf_cmd_send/recv`, `perf_service_work`, `perf_enable_service`. Then study the benchmark path: `perf_submit_test()`, `perf_thread_work()`, `perf_copy_chunk()`. Debugfs `run` and `threads_count` are the user entry points.
