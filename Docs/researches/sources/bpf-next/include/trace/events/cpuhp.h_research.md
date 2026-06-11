# Research: sources/bpf-next/include/trace/events/cpuhp.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/cpuhp.h`
- Purpose: tracepoints for CPU hotplug step entry/exit, including multi-instance callbacks.
- Important symbols/configuration: `cpuhp_enter`, `cpuhp_multi_enter`, and `cpuhp_exit` log CPU, target/state, step index, callback function pointer, and return code where applicable.
- Dependencies: `linux/tracepoint.h`.
- Integration role: instruments CPU hotplug state-machine execution, especially callback dispatch ordering.
- Risks: `cpuhp_multi_enter` accepts a `node` argument but does not record it, so per-node callback identity is lost in the trace. Function pointers are printed symbolically, which depends on kallsyms availability.
- Study notes: useful for correlating hotplug failures to a specific step and callback.
