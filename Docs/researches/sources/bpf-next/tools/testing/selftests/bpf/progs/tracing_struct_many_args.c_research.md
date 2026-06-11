# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_struct_many_args.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tracing_struct_many_args.c`
Purpose: continuation of tracing ABI tests for functions with many scalar and struct arguments. Important symbols: local struct layouts, capture globals `t7_*`, `t8_*`, `t9_*`, and paired `fentry`/`fexit` programs for testmod functions `*_7` through `*_9`. Dependencies/integration: depends on test module function signatures and register assignment across long argument lists. Risks/study: focus on where struct arguments appear once the call already consumes many argument registers.
