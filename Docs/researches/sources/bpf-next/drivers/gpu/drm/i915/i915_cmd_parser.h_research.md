# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_cmd_parser.h

Source group: `group-001688-f346631be8c1`
Grouped report: `Docs/researches/groups/group-001688-f346631be8c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_cmd_parser.h`
- Purpose: public declarations for command parser setup, cleanup, execution, and version reporting.
- Important symbols: `intel_engine_init_cmd_parser()`, `intel_engine_cleanup_cmd_parser()`, `intel_engine_cmd_parser()`, `i915_cmd_parser_get_version()`, `I915_CMD_PARSER_TRAMPOLINE_SIZE`.
- Dependencies/integration: used by engine bring-up and command submission paths.
- Risks: callers need to size trampoline space correctly and honor parser enablement requirements.
- Study notes: this header exposes the parser as an engine service, not a standalone module.
