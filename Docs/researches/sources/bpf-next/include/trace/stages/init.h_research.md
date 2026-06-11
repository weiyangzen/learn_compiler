# Research: sources/bpf-next/include/trace/stages/init.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/stages/init.h`
- Purpose: initializes per-trace-system metadata used by later generation stages.
- Important symbols/config: creates `TRACE_SYSTEM_STRING`; redefines `TRACE_DEFINE_ENUM` and `TRACE_DEFINE_SIZEOF` to emit `trace_eval_map` entries both in initdata and `_ftrace_eval_map`.
- Dependencies/integration: foundational stage included by `trace_events.h` and `trace_custom_events.h`; exports enum/sizeof mappings to user-space tooling.
- Risks/study notes: the generated symbol names incorporate `TRACE_SYSTEM`; collisions matter if systems are misdeclared.
