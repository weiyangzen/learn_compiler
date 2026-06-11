# Research: sources/bpf-next/net/sctp/tsnmap.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/tsnmap.c`
Purpose: bitmap-backed TSN tracking for receive-side duplicate detection, cumulative ACK advancement, gap ACK generation, skipping, and reneging.

Important symbols/configuration: `sctp_tsnmap_init/free/check/mark/skip/renege/pending/num_gabs`, plus internal helpers `sctp_tsnmap_update()`, `sctp_tsnmap_find_gap_ack()`, `sctp_tsnmap_grow()`. Core state: `base_tsn`, `cumulative_tsn_ack_point`, `max_tsn_seen`, `tsn_map`, `len`.

Dependencies: SCTP TSN comparison macros (`TSN_lt/lte`), bitmap helpers, and transport sack-generation side effect in `sctp_tsnmap_mark()`.

Integration role: foundational receive bookkeeping used by data delivery, SACK creation, forward-TSN processing, and partial-delivery logic.

Risks: wraparound-sensitive arithmetic is hidden behind TSN macros; direct arithmetic is still used for gaps and lengths, so bounds assumptions matter. `sctp_tsnmap_grow()` allocates with `GFP_ATOMIC` and caps at `SCTP_TSN_MAP_SIZE`; out-of-range TSNs become invalid rather than tracked. `sctp_tsnmap_skip()` can shift/zero the bitmap aggressively when forward progress jumps.

Study notes: the “no gaps and gap==0” fast path in `mark()` avoids touching the bitmap for in-order traffic. Gap ACK iteration is relative to cumulative ACK point, not raw TSN numbers.
