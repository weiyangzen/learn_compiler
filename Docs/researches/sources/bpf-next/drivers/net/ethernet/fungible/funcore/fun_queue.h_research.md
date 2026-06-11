# Research: sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_queue.h

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_queue.h`
- Purpose: declarations and lightweight helpers for Fungible queue groups.
- Important symbols/config: `struct fun_queue` models one CQ/SQ plus optional RQ; `struct fun_queue_alloc_req` is the allocator input; helpers like `fun_sqe_at()`, `funq_sq_post_tail()`, `funq_cqe_info()`, and `funq_rq_post()` encode ring addressing/doorbell behavior.
- Dependencies/integration: used by `fun_dev.c` and higher layers; references HCI types such as `fun_eprq_rqbuf` and `fun_cqe_info`.
- Risks/study notes: field layout is performance-sensitive and heavily shared across layers; note the include guard typo `_FUN_QEUEUE_H`, which is harmless internally but easy to notice when auditing.
