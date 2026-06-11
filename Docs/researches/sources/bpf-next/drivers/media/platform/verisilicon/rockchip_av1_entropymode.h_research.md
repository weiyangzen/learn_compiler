# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_av1_entropymode.h

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_av1_entropymode.h`
- Purpose: AV1 entropy-mode schema header defining constants, enums, and the packed in-memory layouts for `av1cdfs` and `mvcdfs`.
- Important symbols: large macro set for context sizes and CDF dimensions, enums like `blocksizetype`, `filterintramodetype`, `frametype`, `txsize`, `mb_prediction_mode`, `partitiontype`, structs `mvcdfs` and `av1cdfs`, plus function declarations for CDF helpers.
- Configuration/state: `struct av1cdfs` mirrors the many CDF arrays loaded in `rockchip_av1_entropymode.c`, including padding/dummy fields that appear intended to preserve layout.
- Dependencies: Linux integer types and forward declaration of `struct hantro_ctx`.
- Integration role: this is the authoritative ABI-like shape for AV1 entropy state shared across Rockchip AV1 helper code and decode context storage.
- Risks: duplicated/near-duplicated naming (`AV1_REF_CONTEXTS` vs `REF_CONTEXTS`, `MOTION_MODE_CONTEXTS` vs `BLOCK_SIZE_TYPES`) increases confusion; layout depends on exact array extents and dummy padding, so changes are high risk.
- Study notes: treat `av1cdfs` as a serialized hardware/software contract, not an abstract model object.
