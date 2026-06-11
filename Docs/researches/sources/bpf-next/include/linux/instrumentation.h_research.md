# Research: sources/bpf-next/include/linux/instrumentation.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/instrumentation.h`
Purpose: annotations for marking instrumentation-safe regions in `noinstr` code.  
Important symbols: `instrumentation_begin()` / `instrumentation_end()` emit objtool annotations when `CONFIG_NOINSTR_VALIDATION` is enabled, otherwise become no-ops.  
Dependencies/integration: tightly coupled to objtool validation and low-level entry/exit code requirements.  
Risks/study notes: comments explain a subtle nesting/control-flow pitfall that requires `_end()` to be a real NOP instruction; this is easy to misuse without reading the rationale.
