# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_regs_cnxk.h

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_regs_cnxk.h`
- Purpose: newer CNXK VF register definitions for the same Octeon EP queue/mailbox model, structurally parallel to the CN9K header.
- Important symbols/config: same register families as CN9K, plus CNXK-only additions visible here: `CNXK_VF_SDP_R_ERR_TYPE_START`/`CNXK_VF_SDP_R_ERR_TYPE(ring)` and `CNXK_VF_SDP_R_OUT_WMARK_START`/`CNXK_VF_SDP_R_OUT_WMARK(ring)`. Bit definitions use literal shifts or `BIT_ULL`.
- Dependencies/integration/risk: consumed by generation-specific queue-register setup paths. Main study point is delta vs CN9K: CNXK exposes more error/watermark control, so callers must not assume the two maps are interchangeable even though most offsets match.
