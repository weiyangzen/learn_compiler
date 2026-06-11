# Research: sources/bpf-next/include/cxl/features.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/cxl/features.h`
CXL feature-discovery/control surface: kernel-known feature UUID constants, feature capability enum, and `cxl_features_state` holding discovered `cxl_feat_entry` arrays. Integration role is binding mailbox-managed device features to fwctl/userspace exposure. Risks are config dependence (`CONFIG_CXL_FEATURES`) and the counted flexible array allocation contract.
