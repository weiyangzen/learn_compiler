# Research: sources/bpf-next/include/trace/events/notifier.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/notifier.h`
Purpose: traces notifier callback registration, unregistration, and execution. Important symbols/configuration: shared `DECLARE_EVENT_CLASS(notifier_info)` is reused by `notifier_register`, `notifier_unregister`, and `notifier_run`, keeping a single field layout of `void *cb` printed as `%ps`. Dependencies: only `linux/tracepoint.h`. Integration role: generic observability for Linux notifier chains without subsystem-specific structs. Risks/study notes: payload is intentionally minimal, so there is no notifier-chain identity or return code; user tooling will likely key off callback symbols.
