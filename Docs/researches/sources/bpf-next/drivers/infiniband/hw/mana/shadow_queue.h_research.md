# Research: sources/bpf-next/drivers/infiniband/hw/mana/shadow_queue.h

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/shadow_queue.h`
- Purpose: provides a tiny ring-buffer abstraction used to remember posted kernel UD/GSI WQEs until hardware completions arrive.
- Key symbols/deps: `struct shadow_queue`, `shadow_queue_*` accessors, `struct shadow_wqe_header`, and UD send/recv shadow entry types.
- Risks/study notes: helpers do no locking and assume caller serialization; `create_shadow_queue()` allocates memory and sets `length/stride` but does not explicitly zero indices, so correctness depends on the containing object being zero-initialized before first use.
