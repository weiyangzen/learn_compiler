# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_rq.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/enic_rq.h`
Purpose: minimal public interface for ENIC-specific receive queue operations.
Important symbols/configuration: exports `enic_rq_cq_service()`, `enic_rq_alloc_buf()`, and `enic_free_rq_buf()`.
Dependencies/integration: used by broader ENIC RX/NAPI code and by generic `vnic_rq` cleanup/fill paths.
Risks: no struct definitions here; callers must already include the right ENIC/vNIC headers.
Study notes: this header indicates ENIC overlays device-specific buffer lifecycle on top of generic `vnic_rq`.
