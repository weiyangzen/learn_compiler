# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/user_sdma.c

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_sdma.c`
- Purpose: implements userspace SDMA request parsing, validation, queue allocation/free, packetization, AHG-based header updates, submission to SDMA engines, deferred wakeup handling, and completion-ring state updates.
- Important symbols/configuration: module params `sdma_comp_size` and `initial_pkt_count`; queue lifecycle via `hfi1_user_sdma_alloc_queues()` / `_free_queues()`; request entrypoint `hfi1_user_sdma_process_request()`; packet builders `compute_data_length()`, `set_txreq_header()`, `set_txreq_header_ahg()`, `user_sdma_send_pkts()`; completion callback `user_sdma_txreq_cb()`.
- Dependencies: `hfi.h`, `sdma.h`, `user_sdma.h`, `common.h`, `trace.h`, SDMA/AHG APIs, header-format macros, pinning/system-pinning helpers, and egress pkey/VL validation from the broader HFI1 stack.
- Integration role: this is the kernel half of the userspace fast-send path, turning a user-provided header template plus IOV/TID metadata into validated SDMA work and completion-ring state transitions.
- Risks/study notes: request parsing is intentionally defensive because user space supplies headers directly. AHG and non-AHG paths update PSN/KDETH differently; the non-AHG path uses `set_pkt_bth_psn()`, while the AHG path does raw PSN arithmetic, so expected-receive sequencing is a key area to audit. `dlid_to_selector()` uses unsynchronized static state, which is lightweight but not obviously race-free.
