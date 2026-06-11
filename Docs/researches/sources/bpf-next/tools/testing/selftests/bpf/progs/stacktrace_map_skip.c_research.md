# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_map_skip.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stacktrace_map_skip.c`
Purpose: specifically test skip counts equal to full buffer depth. `oncpu()` runs only for a chosen pid and when `control==0`, asks for stack ids and stack data with `TEST_STACK_DEPTH` skip, and sets `failed` based on old-kernel unsupported behavior or incorrect zero-filled output. Integration role is regression coverage for edge-case skip semantics.
