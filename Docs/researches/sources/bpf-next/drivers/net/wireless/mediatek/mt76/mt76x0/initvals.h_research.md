# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals.h

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals.h`
- Purpose: static BBP switch table keyed by band/bandwidth.
- Important symbols: `mt76x0_bbp_switch_tab`, entries of `struct mt76x0_bbp_switch_item` pairing RF mode masks with BBP register/value writes.
- Dependencies: `phy.h` for RF band/width flags and `MT_BBP(...)` register macros from included headers.
- Integration role: consumed by initialization and runtime channel-setting code to apply band/bandwidth-specific BBP tuning.
- Risks: pure magic constants; correctness depends on exact register semantics and matching mask logic in callers.
- Study notes: treat this as calibration data, not algorithmic logic. The caller’s filter expression determines which rows become active.
