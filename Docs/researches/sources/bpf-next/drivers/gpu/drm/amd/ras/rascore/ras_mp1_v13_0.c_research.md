# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1_v13_0.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1_v13_0.c`
Purpose: MP1 v13 implementation for querying valid MCA bank counts and dumping registers via message IDs. Important symbols: `RAS_MP1_MSG_*`, `mp1_v13_0_get_bank_count`, `mp1_v13_0_dump_bank`, `mp1_ras_func_v13_0`; depends on MP1 sys hooks `mp1_get_valid_bank_count` and `mp1_dump_valid_bank`; integration role is version-specific message selection for CE/DE/UE flows; risk: the `>= MAX_*_BANKS_PER_QUERY` guard rejects counts equal to the named maximum, so the limit is intentionally or accidentally exclusive.
