# Research: sources/elfutils/libdwfl_stacktrace/libdwfl_stacktraceP.h

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libdwfl_stacktrace/libdwfl_stacktraceP.h`
Internal header that wires the public stacktrace API to libdwfl internals: defines tracker entry payloads, embeds the generated concurrent tables plus rwlocks, and declares add/remove hooks used when `dwfl->process->pid` becomes known or when `dwfl_end()` runs. Dependencies are `libdwflP.h`, the two hash-table headers, and internal `INTDECL` PLT-avoidance macros; integration risk is that this file reaches into `Dwfl` private state, so layout changes in libdwfl directly affect the stacktrace layer.
