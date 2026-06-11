# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw_utils.c

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_hw_utils.c`
- Purpose: low-level register and helper routines shared by hardware-specific code.
- Important symbols: `aq_hw_read_reg()`, `aq_hw_write_reg()`, `aq_hw_read_reg64()`, bitfield helpers, `aq_hw_invalidate_descriptor_cache()`, `aq_hw_err_from_flags()`, `aq_hw_num_tcs()`, `aq_hw_q_per_tc()`.
- Dependencies/integration: depends on `aq_hw.h`, uses MMIO accessors and the alive-check register from `aq_hw_caps_s`, and calls Atlantic LLH helpers for descriptor-cache invalidation.
- Risks/study notes: unplug detection is inferred from repeated `U32_MAX`/`U64_MAX` reads and a second alive-check register; the cache invalidation path polls in atomic context, so it is sensitive to hardware responsiveness.
