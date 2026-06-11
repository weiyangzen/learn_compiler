# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/regs.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/regs.h`
- Purpose: central register/bitfield catalog for `mt7996`, including per-band base indirection and revision-dependent offsets. `struct mt7996_reg_desc`, `struct __base`, `struct __map`, `enum base_rev`, and `enum offs_rev` define how runtime code translates logical blocks to actual MMIO addresses.
- Important symbols/integration: `__BASE()` and `__OFFS()` are the core abstraction points; almost every block macro (`MT_WF_TMAC`, `MT_WF_DMA`, `MT_WF_MIB`, `MT_WFDMA0`, interrupt masks, remap registers, LED/debug/PHYRX/WED-related areas) depends on `dev->reg`. Risks/study notes: many counters are marked clear-on-read, some offsets are revision-specific, and several interrupt bits/macros differ across chips (`mt7990`/`mt7992` comments), so callers must pair the right SoC mode with the right masks.
