# Research: sources/bpf-next/drivers/infiniband/core/mad_rmpp.h

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/mad_rmpp.h`
- Purpose: small private interface for RMPP helpers used by MAD core.
- Important symbols/config:
  - Result enum: `IB_RMPP_RESULT_PROCESSED`, `CONSUMED`, `INTERNAL`, `UNHANDLED`.
  - Declares send/receive processing, retry, cancellation, and the special send completion handler for internally generated RMPP control traffic.
- Dependencies:
  - Depends on `ib_mad_send_wr_private`, `ib_mad_agent_private`, and `ib_mad_recv_wc` types from private/public MAD headers.
- Integration role:
  - Keeps `mad.c` decoupled from RMPP implementation details while allowing send/receive completion paths to branch on RMPP-specific outcomes.
- Risks:
  - Semantics of the result enum are subtle; callers must distinguish “message handled internally” from “completion should continue normally”.
- Study notes:
  - Best read side-by-side with the RMPP call sites in `mad.c` (`ib_post_send_mad`, `ib_mad_complete_recv`, `ib_mad_complete_send_wr`, timeout retry path).
