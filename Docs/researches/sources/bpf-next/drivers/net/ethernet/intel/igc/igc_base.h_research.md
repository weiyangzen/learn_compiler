# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_base.h

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_base.h`
- Purpose: small shared base header for `igc` descriptor layouts, SRRCTL field encodings, and base helper declarations.
- Important symbols/config: `union igc_adv_{tx,rx}_desc`, `struct igc_adv_tx_context_desc`, timestamp-related TX descriptor bits (`IGC_ADVTXD_MAC_TSTAMP`, `*_REG_*`, `*_TIMER_*`), `IGC_RAR_ENTRIES`, and `IGC_SRRCTL_*` field macros.
- Dependencies/integration role: included by `igc.h` and base/data-path code to interpret DMA descriptor memory and compose SRRCTL register values.
- Risks/study notes: timestamp register/timer selector bits are packed into the same TX descriptor control space, so callers must combine them correctly; SRRCTL helpers encode buffer sizes in hardware units rather than bytes.
