# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_axuser_masks.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_axuser_masks.h`
Bitfield definitions for the `ARC_FARM_KDMA_CTX_AXUSER` register block (`AXUSER` prototype). Purpose is to describe how HB/LB AXI user metadata is packed: ASID, MMU bypass, ordering, snoop, reduction and atomic controls, QoS, reserved bits, E2E coordinates, and override words. Important symbols are the `_SHIFT`/`_MASK` pairs for composite fields like `HB_WR_REDUCTION_*`, `HB_RD_ATOMIC_*`, and split write/read fields such as `HB_ASID_WR/RD`. Dependencies are direct on the matching regs header for actual addresses; by itself this file only defines encoding. Integration role is to let driver code build correct AXI sideband values for KDMA context traffic. Risks: write and read halves often share a register with different bit positions, and reserved fields are exposed explicitly, so accidental writes outside intended bits are easy.
