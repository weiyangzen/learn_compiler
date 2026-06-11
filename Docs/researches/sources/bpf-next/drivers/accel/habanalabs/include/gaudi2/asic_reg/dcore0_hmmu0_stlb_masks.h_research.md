# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_stlb_masks.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_stlb_masks.h`
Bitfields for `DCORE0_HMMU0_STLB` (`STLB`). Purpose is second-level TLB/cache management: busy state, ASID, hop0 physical address programming, targeted and global invalidation, feature enables, AXI cache policy, hop configuration, link-list lookup masking, SRAM/cache invalidation state, per-hop set thresholds, multi-hit interrupt control, L0 cache config, range invalidation with optional ASID, and ASID scrambler control/matrices. Important symbols include `STLB_FEATURE_EN_*`, `HOP_CONFIGURATION_*`, `MEM_CACHE_CONFIG_*`, range invalidation registers, and the long ASID scrambler polynomial matrix series. Dependency is on the matching regs header. Integration role is controlling translation caching behavior beneath the MMU proper. Risks include subtle invalidation semantics and many performance/correctness tuning bits whose names imply hardware-sensitive behavior.
