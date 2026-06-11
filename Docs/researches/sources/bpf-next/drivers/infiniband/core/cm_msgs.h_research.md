# Research: sources/bpf-next/drivers/infiniband/core/cm_msgs.h

Source group: `group-001964-de7cd614207c`
Grouped report: `Docs/researches/groups/group-001964-de7cd614207c_research.md`

## `sources/bpf-next/drivers/infiniband/core/cm_msgs.h`
- `Purpose:` Small CM wire-message helper header for QP-type encoding/decoding and shared constants.
- `Important symbols/configuration:` Defines `IB_CM_CLASS_VERSION` as `2`. `cm_req_get_qp_type()` maps request transport fields to `IB_QPT_RC`, `IB_QPT_UC`, or `IB_QPT_XRC_TGT`. `cm_req_set_qp_type()` writes the corresponding transport/extended transport bits, including XRC initiator encoding. `enum cm_msg_response` classifies whether an MRA/REJ refers to a REQ, REP, or other message. `cm_rep_get_qpn()` selects between `LOCAL_QPN` and `LOCAL_EE_CONTEXT_NUMBER` for XRC initiators.
- `Dependencies:` IBTA volume 1 chapter 12 definitions, MAD helpers, and public `ib_cm.h`.
- `Integration role:` Shared by `cm.c` to keep field-level encoding logic localized and consistent with CM message layouts.
- `Risks and study notes:` Only a subset of transport encodings is recognized here; unsupported values collapse to `0`. This header is a good starting point for understanding how wire-level CM fields map onto `enum ib_qp_type`.
