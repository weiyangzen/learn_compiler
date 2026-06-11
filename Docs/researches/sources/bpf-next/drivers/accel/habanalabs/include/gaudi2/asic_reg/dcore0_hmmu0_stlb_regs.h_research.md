# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_stlb_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_hmmu0_stlb_regs.h`
Address map for `DCORE0_HMMU0_STLB`. It exposes STLB busy/state, hop0 PA registers, invalidation controls, feature/cache/hop configuration, cache invalidation and range invalidation registers, per-hop thresholds, multi-hit interrupt controls, and ASID scrambler matrix programming. Dependency is on `dcore0_hmmu0_stlb_masks.h` for meaning. Integration role is the concrete MMIO interface for translation-cache maintenance and tuning. Study note: the scrambler matrix region is unusually large for an auto-generated header and likely deserves focused study if ASID scrambling matters.
