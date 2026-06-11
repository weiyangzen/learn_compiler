# Research: sources/bpf-next/include/net/sctp/tsnmap.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/tsnmap.h`
- Purpose: receive-side TSN tracking API for out-of-order data and SACK generation.
- Important symbols: `struct sctp_tsnmap`, `struct sctp_tsnmap_iter`, `sctp_tsnmap_init()`, `check()`, `mark()`, `skip()`, `renege()`, gap/dup helpers, and inline accessors for CTSN/max-seen/dup array.
- Dependencies/integration: depends on SCTP constants and transport type; association peer state embeds a `sctp_tsnmap`.
- Risks: wraparound-aware TSN accounting and fixed tracking size are subtle; duplicate bookkeeping is intentionally capped (`SCTP_MAX_DUP_TSNS`), and invalid TSNs can be “too large to track”.
- Study notes: this is the concrete implementation boundary for the RFC “mapping array” concept referenced throughout association comments.
