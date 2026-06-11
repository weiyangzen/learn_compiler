# Research: sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_queue.c

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_queue.c`
- Purpose: shared queue/ring engine for Fungible devices; allocates coherent rings, creates SQ/CQ/RQ device resources, manages IRQ registration, fills receive buffers, processes completions, and handles CQE-in-RQ-buffer reassembly.
- Important symbols/config: `fun_alloc_ring_mem()/fun_free_ring_mem()` abstract coherent ring + optional writeback + optional software ring allocation; `fun_sq_create()` and `fun_cq_create()` emit admin create commands; `fun_alloc_queue()` seeds queue IDs/doorbells and allocates ring memory; `fun_process_cq()` / `__fun_process_cq()` parse CQEs, honor phase bits, optionally pull payload from RQ buffers, and re-arm CQ doorbells.
- Dependencies/integration: depends on `fun_dev` for admin submission and doorbell math, and on `fun_hci.h` for queue descriptors and completion/data-op formats; this is the mechanical backbone used by admin and data queues.
- Risks/study notes: scattered CQE payload reassembly uses `GFP_ATOMIC` and can fail under pressure, in which case the completion is converted to an error-like response; queue 0 has special implicit doorbell handling; DMA syncing around RQ buffers is subtle and worth tracing before modifying RX-path logic.
