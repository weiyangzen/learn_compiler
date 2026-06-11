# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_execlists_submission.h

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_execlists_submission.h`
- Purpose: public declarations for the execlists backend plus context-status notifier enum values.
- Important symbols/configuration: `INTEL_CONTEXT_SCHEDULE_IN`, `INTEL_CONTEXT_SCHEDULE_OUT`, `INTEL_CONTEXT_SCHEDULE_PREEMPTED`, setup entrypoint `intel_execlists_submission_setup()`, debug dump helpers, and `intel_engine_in_execlists_submission_mode()`.
- Dependencies: forward declarations only for printer, request, context, engine, and GT types.
- Integration role: used by engine init and debug/reporting code to bind or introspect the execlists backend.
- Risks: the enum values are notifier API surface; consumers must treat them as state labels, not as exhaustive context lifecycle.
- Study notes: this header is intentionally narrow; nearly all behavior lives in the `.c`.
