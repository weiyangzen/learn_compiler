# Research: sources/bpf-next/net/sctp/chunk.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/chunk.c`
Purpose: implements SCTP outbound message/chunk aggregation and fragmentation support around `struct sctp_datamsg`.

Important symbols/configuration:
- `sctp_datamsg_new()/put()/destroy()/free()` manage refcounted message containers whose `chunks` list holds fragmented DATA chunks.
- `sctp_datamsg_from_user()` fragments user payload from `iov_iter` into DATA chunks using association frag point, AUTH overhead, SACK bundling heuristics, cookie-echo reserve, and per-message expiry policy.
- `sctp_chunk_abandoned()` evaluates PR-SCTP abandonment policies: TTL, RTX, and default timed expiry.
- `sctp_chunk_fail()` marks the entire message as failed with a send error.

Dependencies:
- SCTP stream interface for `make_datafrag`, AUTH helpers, user-copy into chunks, PR-SCTP policy macros, ULP event generation.

Integration role:
- Bridges userspace send semantics into transport-ready DATA chunk lists and later feeds send-failure notifications when teardown occurs.

Risks:
- Fragment sizing depends on current `frag_point`; fallback to minimum fragment point only logs a warning.
- AUTH overhead reduces payload room dynamically; wrong assumptions here would mis-size chunks.
- Message-level failure propagates across all fragments during destruction.

Study notes:
- The unit of reliability/user notification is the datamsg, not an individual chunk.
- First-fragment sizing deliberately reserves headroom for piggyback control chunks.
