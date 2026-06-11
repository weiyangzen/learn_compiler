# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_tsn.h

Source group: `group-002518-4dada6fe5775`
Grouped report: `Docs/researches/groups/group-002518-4dada6fe5775_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_tsn.h`
- Purpose: public TSN/FPE declarations and a few inline helpers for `igc`.
- Important symbols: `IGC_RX_MIN_FRAG_SIZE`, `SMD_FRAME_SIZE`, `enum igc_txd_popts_type`, `igc_fpe_is_pmac_enabled`, `igc_fpe_handle_mpacket`, `igc_fpe_transmitted_smd_v`.
- Dependencies: ETHTOOL MMSV event handling, RX/TX descriptor bit fields, and adapter FPE state.
- Integration role: lightweight interface between generic RX/TX paths and TSN/FPE logic; inline handlers classify special SMD verify/response frames and dispatch MMSV events.
- Risks: SMD detection assumes exact zeroed 60-byte frames; inline logic couples directly to descriptor encoding and event semantics.
- Study notes: useful as the contract layer for how normal packet paths recognize preemption control frames without pulling in the full TSN implementation.
