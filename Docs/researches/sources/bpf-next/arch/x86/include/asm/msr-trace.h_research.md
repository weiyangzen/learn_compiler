# Research: sources/bpf-next/arch/x86/include/asm/msr-trace.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/msr-trace.h`
- Purpose: tracepoint definitions for MSR/PMC accesses.
- Key symbols/config: `TRACE_SYSTEM msr`, event class `msr_trace_class`, events `read_msr`, `write_msr`, `rdpmc`.
- Dependencies/integration: consumed by tracepoint infrastructure and included by code using `DECLARE_TRACEPOINT` in `msr.h`.
- Risks: trace format is user-visible to tracing tooling; changes affect trace consumers.
- Study notes: simple wrapper around `DECLARE_EVENT_CLASS` / `DEFINE_EVENT`.
