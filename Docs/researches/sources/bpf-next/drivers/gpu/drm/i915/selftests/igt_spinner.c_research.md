# Research: sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_spinner.c

Source group: `group-001695-c6a6e50527f4`
Grouped report: `Docs/researches/groups/group-001695-c6a6e50527f4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/selftests/igt_spinner.c`
Purpose: reusable GPU spinner primitive that submits a self-looping batch and tracks start via per-request seqno writes.

Important symbols/configuration: `igt_spinner_init()` allocates HWS and batch objects; `igt_spinner_pin()` pins/maps them in a context VM; `igt_spinner_create_request()` emits a batch that stores request seqno then loops back to itself; `igt_spinner_end()` patches first instruction to `MI_BATCH_BUFFER_END`; `igt_wait_for_spinner()` waits until HWS seqno passes the request seqno.

Dependencies/integration: depends on GEM object pin/map, VMA activation, engine command encodings across generations, and request creation.

Risks: command encoding branches on graphics version; failure to end/fini cleanly can leave a long-running batch. Many request tests rely on this helper for deterministic “active request” state.

Study notes: central utility for hang/cancel/preemption testing.
