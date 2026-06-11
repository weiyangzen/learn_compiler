# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce80/dce80_timing_generator.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce80/dce80_timing_generator.h`
Header only exposes the constructor and states the design intent: DCE8 “inherits” from DCE11 timing-generator code. It depends on shared `timing_generator.h`, `grph_object_id.h`, and the opaque `dce110_timing_generator`/offset types defined elsewhere. Study note: almost all semantics are in the parent generation’s code, so this header is mainly ABI glue for resource construction.
