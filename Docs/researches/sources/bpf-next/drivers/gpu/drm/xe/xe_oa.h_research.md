# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_oa.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_oa.h`
- Purpose: public OA/observation API surface.
- Important symbols/configuration: exports init/register, stream-open/config ioctls, OA timestamp frequency query, and OA-unit lookup for engines.
- Dependencies/integration/risks: this is the narrow interface used by the higher-level observation layer and possibly engine code that needs OA unit IDs.
