# Research: sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_hw.h

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_hw.h`
- Purpose: Holds fixed register and mailbox base offsets plus small hardware constants.
- Important symbols/configuration: Per-board mailbox base addresses, mailbox control/mask offsets, `RNPGBE_DMA_AXI_EN`, and `RNPGBE_MAX_QUEUES`.
- Dependencies: Included by chip/main code.
- Integration role: Constant table for rnpgbe hardware/firmware interface.
- Risks: No comments on register semantics beyond names; correctness depends on these offsets matching firmware/hardware revisions.
- Study notes: This header is the map that `rnpgbe_init_hw()` uses to populate `mucse_mbx_info`.
