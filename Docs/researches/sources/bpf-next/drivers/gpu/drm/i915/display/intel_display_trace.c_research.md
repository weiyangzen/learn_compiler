# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_trace.c

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_trace.c`
- Purpose: the single translation unit that instantiates tracepoints by defining `CREATE_TRACE_POINTS` and including `intel_display_trace.h`.
- Important details: the `#ifndef __CHECKER__` guard avoids confusing static-analysis/checker tooling with tracepoint generation. Risks/study notes: this file must remain unique in the build, otherwise tracepoint symbol duplication occurs.
