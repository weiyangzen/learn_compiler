# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu9_baco.h

Source group: `group-001587-d09dd505d329`
Grouped report: `Docs/researches/groups/group-001587-d09dd505d329_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu9_baco.h`
- Purpose: header for the SMU9 BACO helpers.
- Important symbols/config: exposes `smu9_get_bamaco_support()` and `smu9_baco_get_state()`, and pulls in `common_baco.h` for BACO enums/definitions.
- Dependencies/integration: small bridge between generic hwmgr code and the SMU9 BACO implementation.
- Risks/study notes: carries the same “bamaco” naming typo as the implementation, which is a searchability/API cleanliness issue more than a functional one.
