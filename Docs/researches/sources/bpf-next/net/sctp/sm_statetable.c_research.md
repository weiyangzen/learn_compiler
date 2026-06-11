# Research: sources/bpf-next/net/sctp/sm_statetable.c

Source group: `group-004138-efe673f9f22e`
Grouped report: `Docs/researches/groups/group-004138-efe673f9f22e_research.md`

## `sources/bpf-next/net/sctp/sm_statetable.c`
- Purpose: defines the SCTP state machine dispatch tables. It maps `(event type, subtype/chunk id, association state)` to a named handler function in `sm_statefuns.c`.
- Important symbols:
  - `sctp_sm_lookup_event(...)`: top-level dispatcher for chunk, timeout, other, and primitive events.
  - `sctp_chunk_event_lookup(...)`: secondary dispatcher for chunk IDs, including remapping aliases like `SCTP_CID_I_DATA -> SCTP_CID_DATA`.
  - `DO_LOOKUP(...)`: bounds-checks subtype indices for non-chunk tables and falls back to `bug` on impossible values.
  - `struct sctp_sm_table_entry bug = { .fn = sctp_sf_bug, ... }`: sentinel for invalid dispatch.
  - Macro-built tables such as `TYPE_SCTP_INIT`, `TYPE_SCTP_ABORT`, `TYPE_SCTP_EVENT_TIMEOUT_T3_RTX`, then the backing arrays `chunk_event_table`, `primitive_event_table`, `other_event_table`, `timeout_event_table`.
- Dependencies visible here:
  - Requires enum ordering and sizes from `<net/sctp/sctp.h>` and `<net/sctp/sm.h>`.
  - Function pointers all target `sctp_sf_*` handlers defined elsewhere.
  - Uses kernel logging (`pr_warn`) to flag impossible subtype indices as possible attacks.
- Integration role: this file is the declarative control plane for the SCTP state machine. It does no protocol work itself; it decides which handler should run for each inbound chunk, timeout, internal event, or ULP primitive in each SCTP state.
- Risks:
  - Table correctness is tightly coupled to enum order and `SCTP_STATE_NUM_STATES`/`SCTP_NUM_*` sizes. A mismatch in headers would silently misdispatch.
  - Macro-expanded tables are compact but hard to audit; wrong handler selection is easy to introduce and hard to spot in review.
  - Alias handling for `I_DATA`, `I_FWD_TSN`, PAD, AUTH, ADDIP, RECONF, and unknown chunks is centralized here; mistakes affect protocol feature gating globally.
  - Some “ignore” or “discard” choices are policy decisions with interoperability consequences, especially around shutdown, OOTB, and extension chunks.
- Study notes:
  - Read this as the index into `sm_statefuns.c`: pick a chunk/state cell here, then inspect the referenced handler there.
  - The file exposes the protocol’s high-level shape clearly: base chunks, extensions (ADDIP/PR-SCTP/RECONF/AUTH), ULP primitives, internal “other” events, and timer expirations are all separate dispatch domains.
  - The most important maintenance rule is preserving the table/state ordering contract; the code assumes direct array indexing by enum values.
