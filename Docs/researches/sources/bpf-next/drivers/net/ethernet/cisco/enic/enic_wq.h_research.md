# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_wq.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_wq.h`
Purpose: public declarations for ENIC-specific transmit completion helpers.
Important symbols/configuration: exports `enic_free_wq_buf()` and `enic_wq_cq_service()`.
Dependencies/integration: consumed by the main ENIC transmit/NAPI/interrupt paths.
Risks: none visible beyond requiring callers to provide valid `struct enic`/`struct vnic_wq`.
Study notes: very small surface; all policy lives in `enic_wq.c`.
