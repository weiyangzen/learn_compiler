# Research: sources/bpf-next/include/uapi/linux/dev_energymodel.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/dev_energymodel.h`
Purpose: auto-generated YNL/netlink UAPI for exposing device energy-model performance domains and performance tables. Important symbols: family metadata `DEV_ENERGYMODEL_FAMILY_*`, perf-state and perf-domain flag enums, attribute ID enums for perf domain/table/state payloads, command enums `DEV_ENERGYMODEL_CMD_*`, and multicast group `DEV_ENERGYMODEL_MCGRP_EVENT`. Dependencies/integration: generated from a YAML netlink spec; consumers should treat it as a family/attribute ID contract rather than hand-authored logic. Risks/study notes: since it is generated, manual edits are forbidden and regeneration must preserve numbering; payload meaning is encoded entirely by enum IDs and associated spec comments.
