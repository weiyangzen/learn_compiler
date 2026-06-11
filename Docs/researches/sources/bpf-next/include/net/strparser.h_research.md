# Research: sources/bpf-next/include/net/strparser.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/strparser.h`
Purpose: stream parser framework that turns byte streams on a locked socket into framed messages for upper layers such as BPF/TLS. Important symbols: `struct strparser`, `struct strp_callbacks`, `strp_init/process/data_ready/stop/done`, `strp_pause()/strp_unpause()`, per-message metadata in `strp_msg`, and stats structs `strp_stats` / `strp_aggr_stats`. Dependencies/integration: depends on `struct sock`, `sk_buff`, delayed/workqueue execution, and callback-provided `read_sock`/`parse_msg` logic. Risks/study notes: parser state is split across socket lock, work items, timers, and skb control-buffer overlays (`struct sk_skb_cb`), so cb layout compatibility and pause/abort/interruption handling are key study areas.
