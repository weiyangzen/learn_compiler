# Research: sources/bpf-next/tools/verification/rvgen/rvgen/templates/dot2k/trace.h

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/verification/rvgen/rvgen/templates/dot2k/trace.h`
`rv_trace.h` snippet template for a monitor’s event/error tracepoints. Integration is conditional on `CONFIG_RV_MON_%%MODEL_NAME_UP%%`, so it is build-gated and safe to include globally.
