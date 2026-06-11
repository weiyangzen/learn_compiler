# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/cmd_parser.h

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/cmd_parser.h`
- Purpose: public header for initializing/cleaning the GVT command parser and invoking ring/context scanning APIs.
- Important symbols/config: `GVT_CMD_HASH_BITS`; prototypes for parser init/cleanup and scan/shadow entrypoints.
- Dependencies/integration: forward-declares `intel_gvt`, `intel_vgpu`, workload, and WA-context types; consumed by GVT submission code that needs parser services.
- Risks/study notes: header exposes only coarse entrypoints; all policy/detail lives in `cmd_parser.c`.
