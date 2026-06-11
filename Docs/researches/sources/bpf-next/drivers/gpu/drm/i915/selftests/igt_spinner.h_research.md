# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_spinner.h

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_spinner.h`
Purpose: spinner API and state definition.

Important symbols/configuration: `struct igt_spinner` stores GT, objects, pinned VMAs, mapped batch pointer, and seqno buffer; exports init/pin/fini/create/end/wait helpers.

Dependencies/integration: ties together GEM, context, request, and selftest layers.

Risks: callers must honor lifecycle: init → pin/create_request → end/fini.

Study notes: small header, but the struct fields reveal how spinner state is represented.
