# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cs.h

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cs.h`
Purpose: shared types for the command submission parser and helper declarations.

Important symbols/configuration:
- `AMDGPU_CS_GANG_SIZE` is fixed at 4.
- `struct amdgpu_cs_chunk` stores copied chunk metadata/payload.
- `struct amdgpu_cs_post_dep` describes post-submit syncobj signaling state.
- `struct amdgpu_cs_parser` is the central state bag: device/file/context, chunks, entities/jobs, BO exec state, migration thresholds, user fence BO, post-deps, and sync accumulator.
- Declares `amdgpu_cs_find_mapping()`.

Dependencies:
- Pulls in `drm_exec`, `amdgpu_job`, `amdgpu_bo_list`, and `amdgpu_ring`.

Integration role:
- Defines the internal submission pipeline state shared across helper functions in `amdgpu_cs.c`.

Risks:
- Parser struct lifetime spans many subsystems; any new field typically needs explicit cleanup in `amdgpu_cs_parser_fini()`.

Study notes:
- Good companion while reading `amdgpu_cs.c`; nearly every function mutates a parser field.
