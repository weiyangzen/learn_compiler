# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/stlb_masks.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/stlb_masks.h`
- Auto-generated bitfield definitions for the `STLB` block, which appears to be a shared TLB/cache invalidation unit.
- Important fields: cache invalidation producer/index/base address splits; feature enables for multi-page-size, lookup, bypass, tracing, follower, and caching; AXI cache attributes; hop configuration; link-list lookup mask and enable/clear bits; invalidate-all sequencing; invalidate status counters; SRAM init busy indicators.
- Integration role: pairs with `stlb_regs.h` and provides all field-level decoding needed for TLB invalidation and feature setup. Risk is semantic: several enable bits interact (`LOOKUP_EN`, `BYPASS`, `CACHING_EN`) and bad combinations could disable translation behavior. Study notes: separate invalidation flow fields from persistent feature configuration before analyzing callers.
