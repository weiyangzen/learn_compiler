# Research: sources/bpf-next/include/trace/events/capability.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/capability.h`
- Purpose: defines a single `cap_capable` tracepoint for capability checks in `commoncap.c`.
- Important symbols/configuration: fields capture `cred`, `target_ns`, `capable_ns`, capability number, and return code; `capable_ns` is explicitly nulled unless the check succeeded (`ret == 0`).
- Dependencies: `linux/cred.h`, `linux/tracepoint.h`, `linux/user_namespace.h`.
- Integration role: provides a stable hook for observing capability decisions across user namespaces without embedding policy logic in tracers.
- Risks: output is pointer-heavy and intentionally low-level; consumers must interpret namespace pointers and numeric capability IDs elsewhere. The success-only `capable_ns` assignment changes semantics of the raw argument.
- Study notes: this is a minimal example of a tracepoint used as a security/audit observation hook rather than a broad subsystem telemetry surface.
