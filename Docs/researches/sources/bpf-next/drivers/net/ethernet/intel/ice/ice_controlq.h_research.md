# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_controlq.h

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_controlq.h`
Purpose: declares control queue types, queue/ring state, queue sizing constants, FW API compatibility constants, and helper macros used by the implementation.

- Important symbols/config: max buffer lengths (`ICE_AQ_MAX_BUF_LEN`, `ICE_MBXQ_MAX_BUF_LEN`, `ICE_SBQ_MAX_BUF_LEN`); ring helpers `ICE_CTL_Q_DESC` and `ICE_CTL_Q_DESC_UNUSED`; FW API expectation macros split by MAC (`EXP_FW_API_VER_*`, `*_BY_MAC`); timeouts for AQ init/send.
- Core data structures: `struct ice_ctl_q_ring` carries descriptor DMA state, per-entry DMA arrays, producer/consumer indices, and MMIO register metadata; `struct ice_sq_cd` carries optional writeback desc capture; `struct ice_rq_event_info` wraps received event+buffer; `struct ice_ctl_q_info` aggregates SQ/RQ plus queue sizing and locks.
- Dependencies: `ice_adminq_cmd.h` for descriptor/AQ error types; `struct ice_dma_mem`, `struct mutex`, and HW types come indirectly from broader driver headers.
- Integration role: shared contract between queue transport and all AQ clients; ABI-relevant because queue layout and mask fields must match hardware/FW expectations.
- Risks/study notes: `ICE_CTL_Q_DESC_UNUSED` relies on one empty descriptor invariant; expected FW API versions are compile-time policy, so changing them shifts driver/FW compatibility behavior globally.
