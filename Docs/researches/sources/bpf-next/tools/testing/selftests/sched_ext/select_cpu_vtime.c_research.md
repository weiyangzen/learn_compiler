# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_vtime.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_vtime.c`
Purpose: harness that checks the vtime scheduler actually consumed from the custom DSQ after a brief run. Key assertions: `consumed` false before attach, true after one second. Integration: pass is based on BPF global state rather than UEI exit. Study note: proves enqueue flags/vtime survive the direct-dispatch path.
