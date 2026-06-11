# Research: sources/bpf-next/net/sched/sch_fifo.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_fifo.c`
Purpose: provides minimal FIFO qdiscs: packet-count-based `pfifo`, byte-count-based `bfifo`, and `pfifo_head_drop`.

- `pfifo_enqueue()` enforces `sch->limit` in packets; `bfifo_enqueue()` enforces it in bytes via `qdisc_pkt_len()`. `pfifo_tail_enqueue()` implements tail admission with head-drop replacement when full.
- `__fifo_init()` is shared init/change logic. If userspace provides no options, limits default from `tx_queue_len`, scaled by MTU for `bfifo`. It also sets `TCQ_F_CAN_BYPASS` when the configured limit is nonzero enough to allow direct transmission.
- Offload hooks are small but important: `fifo_offload_init()`, `fifo_offload_destroy()`, `fifo_offload_dump()` map to `TC_SETUP_QDISC_FIFO`.
- Exported helpers matter outside this file: `fifo_set_limit()` sends a synthetic change netlink attr to embedded FIFO-like qdiscs; `fifo_create_dflt()` creates a child qdisc and immediately applies a limit.
- Risks: `fifo_set_limit()` uses a string-prefix check on `ops->id + 1` to detect `*fifo`, which is intentionally hacky; callers must not assume it reconfigures arbitrary qdiscs. `pfifo_head_drop` skips offload init/destroy on purpose (`fifo_hd_init`, `fifo_hd_dump`).
- Study notes: this is foundational infrastructure, since other schedulers frequently create `pfifo_qdisc_ops` children by default.
