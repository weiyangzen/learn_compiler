# Research: sources/bpf-next/tools/testing/selftests/sched_ext/dsp_local_on.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/dsp_local_on.c`
Purpose: loads the scheduler, injects `nr_cpus = libbpf_num_possible_cpus()`, attaches for one second, and expects clean unregistration. Integration: thin userspace wrapper around the BPF-side DSQ-local-on behavior. Study note: no explicit workload generation is needed because normal system scheduling is enough.
