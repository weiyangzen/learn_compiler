# Research: sources/bpf-next/tools/perf/util/tracepoint.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/tracepoint.h`
Defines the tracepoint directory iteration macros `for_each_event` and `for_each_subsystem` plus the validation API. Integration role is convenience glue for tracingfs walkers elsewhere in perf. Study note: these macros bake in directory-type and `id`-file assumptions, so they are more opinionated than generic iterators.
