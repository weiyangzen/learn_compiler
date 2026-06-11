# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_mmap.h

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_mmap.h`
Purpose: prototypes for mmap helpers.

Important symbols/configuration: exposes both implicit-file and explicit-file variants.

Dependencies/integration: shared by tests that need GEM mmap emulation.

Risks: none in header itself.

Study notes: minimal interface wrapper.
