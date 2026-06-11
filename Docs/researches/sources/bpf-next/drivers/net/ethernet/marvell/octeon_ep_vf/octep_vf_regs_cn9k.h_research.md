# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_regs_cn9k.h

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_regs_cn9k.h`
- Purpose: CN9K/CN93 VF register map for Octeon EP Rx/Tx rings and mailbox; all content is preprocessor-only, centered on base offsets plus per-ring address macros using `CN93_VF_RING_OFFSET`.
- Important symbols: config-space offsets (`CN93_VF_CONFIG_*`), input queue registers (`CN93_VF_SDP_R_IN_*`), output queue registers (`CN93_VF_SDP_R_OUT_*`), mailbox registers, and control/status bit definitions like `CN93_VF_R_IN_CTL_*` and `CN93_VF_R_OUT_CTL_*`.
- Dependencies/integration/risk: depends on kernel bit helpers like `BIT_ULL`; intended for low-level hw setup code that programs BAR-mapped VF CSRs. Risks are entirely correctness-of-constants: wrong offsets or bit positions would silently misprogram hardware, and there is no type safety or compile-time validation beyond macro expansion.
