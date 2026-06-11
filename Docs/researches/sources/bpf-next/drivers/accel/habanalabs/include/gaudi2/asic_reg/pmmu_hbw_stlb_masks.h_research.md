# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_hbw_stlb_masks.h

Source group: `group-001005-ade6925e20c1`
Grouped report: `Docs/researches/groups/group-001005-ade6925e20c1_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/pmmu_hbw_stlb_masks.h`
- Auto-generated bitfield definitions for the `PMMU_HBW_STLB` block, covering the high-bandwidth-side shared TLB and its cache/invalidation control.
- Important fields span STLB busy/ASID/hop base registers, cache invalidation parameters, feature enables (`LOOKUP_EN`, `BYPASS`, follower/caching bits), AXI cache attributes, hop configuration, full/range invalidation, memory-cache invalidation state, per-hop set thresholds, multi-hit interrupt mask, L0 cache settings, and ASID scrambler polynomial programming.
- It depends on the companion address map `pmmu_hbw_stlb_regs.h`. Integration role is MMU/TLB control-plane programming. Main risks are subtle hardware-state sequencing issues: invalidation requires correct producer/consumer/set parameters, cache/bypass bits are packed densely, and the scrambler/polynomial registers are easy to misprogram because they are numerous and uniform.
