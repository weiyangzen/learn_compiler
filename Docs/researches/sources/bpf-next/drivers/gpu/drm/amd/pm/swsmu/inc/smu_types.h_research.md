# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_types.h

Source group: `group-001601-b721e664aec6`
Grouped report: `Docs/researches/groups/group-001601-b721e664aec6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/smu_types.h`
Purpose: common SMU vocabulary header generating message enums, clock enums, and feature-bit enums via macro lists. Important symbols are `enum smu_message_type`, `enum smu_clk_type`, `enum smu_feature_mask`, and flags like `SMU_MSG_VF_FLAG`; dependencies are the many `__SMU_DUMMY_MAP(...)` list entries, which act as centralized name registries for later mapping tables. Integration role is cross-ASIC normalization layer; risks are append-only enum ordering sensitivity, duplicate/similar feature names (`DATA_CALCULATIONS` vs `DATA_CALCULATION`), and merge-conflict potential in the giant macro lists.
