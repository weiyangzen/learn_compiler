# Research: sources/bpf-next/tools/tracing/rtla/src/common.h

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/common.h`
- Purpose: shared declarations for rtla/osnoise/timerlat tools and their runtime/config structures.
- Important symbols/config: `osnoise_context`, `common_params`, `osnoise_tool`, `tool_ops`, `should_continue_tracing()`, monitored-CPU iteration macro.
- Dependencies/integration: central contract tying action handling, trace helpers, user workload support, and tool-specific ops together.
- Risks/study notes: structure is broad and cross-cutting; many fields are interpreted differently by different tools, so follow usage sites carefully rather than assuming all fields are always meaningful.
