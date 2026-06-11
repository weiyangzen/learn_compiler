# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/qp.h

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/qp.h`
- Purpose: QP-private API and HFI1-specific send-flag definitions used by the Verbs/RDMA integration layer.
- Important symbols/config: `HFI1_S_*` flags extend the generic `rvt_qp::s_flags`; `HFI1_S_ANY_WAIT_IO` and related composites define wait-state groupings; `hfi1_send_ok()` centralizes the send eligibility predicate; `clear_ahg()` releases AHG state back to SDMA.
- Dependencies/integration: bridges `rdmavt_qp`, `verbs.h`, `sdma.h`, `verbs_txreq.h`, and the PIO send-context API. `qp.c` implements the declared routines.
- Risks: the flag space is shared with generic `RVT_S_*` bits, so the high-bit assignments are part of an implicit contract. `clear_ahg()` has side effects on both QP flags and SDMA resources.
- Study notes: this header is small but important because `hfi1_send_ok()` encodes the core scheduling gate used throughout the QP send path.
